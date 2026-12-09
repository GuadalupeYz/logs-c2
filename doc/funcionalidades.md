# Funcionalidades por entidad

## Agente

Corre en cada máquina que quiero monitorear. Es un solo proceso con un event loop de asyncio: una corrutina por cada archivo que sigue y una corrutina que envía los eventos al colector, unidas por una `asyncio.Queue`.

- Seguir uno o más archivos de log y detectar las líneas nuevas a medida que se escriben.
- Si la última línea todavía no terminó en `\n`, guardarla en un buffer hasta que se complete, sin enviarla cortada.
- Detectar la rotación de un archivo comparando su inodo: terminar de leer el archivo viejo y abrir el nuevo desde el principio. Si el archivo se truncó, volver a leerlo desde el inicio.
- Agregar a cada línea sus metadatos (máquina, archivo, timestamp y nivel detectado: `INFO`, `WARNING`, `ERROR`, etc.) y un identificador único (máquina, archivo, inodo y offset).
- Autenticarse ante el colector con su usuario y credencial al conectarse.
- Enviar los eventos al colector por TCP y descartarlos de su buffer solo cuando el colector los confirma.
- Mandar un heartbeat cada 10 segundos para que el colector sepa que sigue conectado.
- Si se cae la conexión, seguir leyendo, acumular los eventos en un buffer de tamaño máximo, y reconectarse con espera exponencial reenviando lo no confirmado.
- Guardar en disco el offset de cada archivo, para retomar desde ahí si se reinicia.
- Ante `SIGHUP`, recargar la lista de archivos a seguir sin reiniciarse.
- Ante `SIGTERM` o `SIGINT`, guardar los offsets, intentar enviar lo pendiente con un tiempo máximo y cerrar archivos y socket.
- Argumentos de línea de comandos: dirección del colector, archivos a seguir, nombre de la máquina y archivo de credencial.

## Colector

Es el servidor central. Corre en un proceso con un event loop de asyncio y lanza al autenticador como proceso hijo.

- Aceptar conexiones de agentes y de clientes, una corrutina por conexión.
- Autenticar cada conexión nueva enviándole las credenciales al autenticador por el `Pipe`, y cerrarla si son inválidas o si no llega el saludo a tiempo.
- Recibir los eventos de los agentes y ponerlos en la cola interna.
- Agrupar los eventos en lotes (por cantidad o por tiempo) y encolar cada lote en la cola `ingesta` de Celery.
- Confirmar a cada agente los eventos recién cuando ya están encolados en Redis.
- Reenviar cada línea en vivo a los clientes suscriptos cuyo filtro coincida, con una cola de salida por cliente para que un cliente lento no frene a los demás.
- Recibir pedidos de búsqueda, reporte y alertas de los clientes, encolarlos en la cola `consultas` y devolver el resultado cuando esté listo.
- Detectar desconexiones y cerrar las conexiones inactivas (más de 30 segundos sin mensajes), liberando sus recursos.
- Relanzar al autenticador si su proceso termina inesperadamente.
- Llevar la cuenta de cuántos agentes y clientes hay conectados.
- Ante `SIGTERM` o `SIGINT`, apagarse de forma ordenada: dejar de aceptar conexiones, encolar el último lote, cerrar las conexiones y terminar al autenticador.
- Argumentos de línea de comandos: host, puerto, tamaño del lote, URL del broker y archivo de credenciales.

## Autenticador

Es un proceso aparte, hijo del colector, comunicado con él por un `multiprocessing.Pipe`.

- Recibir del colector pedidos con usuario y credencial, y responder si se aceptan o se rechazan.
- Verificar las credenciales con PBKDF2 (un hash lento a propósito), sin frenar al colector.
- Ser el único proceso que lee el archivo de usuarios y sus hashes.
- Distinguir el rol de cada usuario (agente o cliente).
- Ante `SIGHUP`, recargar el archivo de usuarios sin reiniciarse.

## Workers de Celery

Toman las tareas que encola el colector. Hay dos tipos, cada uno con su cola, que pueden correr en máquinas distintas y escalarse por separado.

**Workers de ingesta (cola `ingesta`)**

- `guardar_lote`: insertar un lote de líneas en PostgreSQL en una sola transacción, con `INSERT ... ON CONFLICT DO NOTHING` sobre el identificador único, para que un reintento no duplique datos.
- `evaluar_alertas`: después de guardar el lote, contar en la base las líneas que cumplen cada regla (por ejemplo, más de N `ERROR` de una máquina en un minuto) y registrar la alerta con una clave única (máquina, regla, inicio de la ventana), para que no se registre dos veces.

**Workers de consultas (cola `consultas`)**

- `buscar`: hacer consultas por texto, máquina, nivel y rango de fechas.
- `generar_reporte`: calcular estadísticas de un período, como errores por hora y por máquina.
- `listar_alertas`: devolver las alertas recientes.

**En ambos**

- Confirmar las tareas al terminarlas (`acks_late`), para que, si un worker se cae, otro tome su tarea.
- Reintentar con espera exponencial ante errores de conexión con la base de datos.
- Ser idempotentes: ejecutar una tarea dos veces da el mismo resultado que ejecutarla una.

## Cliente CLI

Herramienta de línea de comandos con subcomandos. Se autentica ante el colector con su usuario y credencial al conectarse.

- `tail`: ver los logs en vivo, con filtros `--maquina`, `--nivel` y `--contiene`.
- `buscar`: hacer una búsqueda en el historial guardado.
- `reporte`: pedir un reporte de un período.
- `alertas`: listar las alertas recientes.

## Base de datos (PostgreSQL)

- `lineas`: cada línea de log con su identificador único (con restricción `UNIQUE`), máquina, archivo, nivel, timestamp y texto.
- `alertas`: las alertas generadas, con la regla que se cumplió, la ventana de tiempo y la cantidad de líneas; la combinación de máquina, regla e inicio de la ventana es única.
- `reportes`: los reportes generados y su resultado.
