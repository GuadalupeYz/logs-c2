# Funcionalidades por entidad

## Agente

Corre en cada máquina que quiero monitorear. Está formado por dos procesos (lector y emisor) comunicados por una `multiprocessing.Queue`.

- Vigilar uno o más archivos de log y detectar las líneas nuevas a medida que se escriben.
- Agregar metadatos a cada línea: nombre de la máquina, archivo de origen, timestamp y nivel detectado (`INFO`, `WARNING`, `ERROR`, etc.).
- Enviar las líneas al colector por TCP.
- Si se cae la conexión, reintentar con backoff sin perder las líneas acumuladas mientras tanto.
- Ante `SIGHUP`, recargar la lista de archivos a vigilar sin reiniciar.
- Ante `SIGTERM` o `SIGINT`, vaciar el buffer pendiente y terminar de forma limpia.
- Argumentos de línea de comandos: dirección del colector, archivos a vigilar y nombre de la máquina.

## Colector

Es el servidor central. Corre en un solo proceso con un event loop de asyncio.

- Aceptar conexiones de agentes y de clientes, y distinguirlas por el primer mensaje que envían (un saludo que indica si es agente o cliente).
- Reenviar cada línea en vivo a los clientes suscriptos cuyo filtro coincida con ella.
- Agrupar las líneas en lotes y encolar en Celery el guardado de cada lote (no una tarea por línea).
- Recibir pedidos de búsqueda y de reporte de los clientes, encolarlos y devolver el resultado cuando esté listo.
- Llevar la cuenta de cuántos agentes y clientes hay conectados.
- Apagarse de forma ordenada ante `SIGTERM` o `SIGINT`.
- Argumentos de línea de comandos: host, puerto y tamaño del lote.

## Workers de Celery

Toman las tareas que encola el colector. Pueden correr varios a la vez, incluso en otras máquinas.

- `guardar_lote`: insertar un lote de líneas en PostgreSQL.
- `evaluar_alertas`: revisar un lote con reglas (por ejemplo, más de N líneas `ERROR` de una misma máquina en un minuto) y registrar una alerta si se cumplen.
- `buscar`: hacer consultas por texto, máquina, nivel y rango de fechas.
- `generar_reporte`: calcular estadísticas de un período, como errores por hora y por máquina.
- Reintentar ante errores de conexión con la base de datos.
- Ser idempotentes, para que un reintento no duplique datos.

## Cliente CLI

Herramienta de línea de comandos con subcomandos.

- `tail`: ver los logs en vivo, con filtros `--maquina`, `--nivel` y `--contiene`.
- `buscar`: hacer una búsqueda en el historial guardado.
- `reporte`: pedir un reporte de un período.
- `alertas`: listar las alertas recientes.

## Base de datos (PostgreSQL)

- `lineas`: cada línea de log con su máquina, archivo, nivel, timestamp y texto.
- `alertas`: las alertas generadas, con la regla que se cumplió y el momento.
- `reportes`: los reportes generados y su resultado.
