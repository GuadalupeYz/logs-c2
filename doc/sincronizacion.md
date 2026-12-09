# Sincronización

El criterio que sigo es que **cada recurso compartido tenga un único dueño**. Si un solo componente puede modificar un recurso, no hay carreras sobre él. Cuando varios componentes necesitan comunicarse, uso colas de mensajes en lugar de compartir estado. Los locks quedan solo para los casos que no se pueden resolver de esas dos formas.

## Recursos compartidos y su dueño

| Recurso | Dueño | Quién más lo usa y cómo |
|---|---|---|
| Offset de cada archivo seguido | La corrutina lectora de ese archivo, en el agente (una sola por archivo) | Nadie más lo modifica. Se guarda en disco para sobrevivir a reinicios. |
| Buffer de eventos pendientes de confirmar | La corrutina emisora del agente | La corrutina lectora le pasa eventos por una `asyncio.Queue`; nunca toca el buffer directamente. |
| Conexiones y lista de clientes suscriptos | El event loop del colector | Todo corre en un solo hilo: ninguna otra tarea puede modificarlas al mismo tiempo. |
| Cola interna de eventos | Producen las corrutinas receptoras, consume la tarea de lotes | Es una `asyncio.Queue`: está hecha para varios productores y consumidores. |
| Archivo de credenciales | El proceso autenticador | El colector nunca lo lee: le pregunta al autenticador por el `Pipe`. |
| Tabla `lineas` | Los workers de ingesta | Los de consultas solo la leen. |
| Tabla `alertas` | Los workers de ingesta | Los de consultas solo la leen. |

## Riesgos en el agente

### Dos tareas actualizando el mismo offset

Cada archivo tiene una única corrutina lectora, y es la única que lee y actualiza su offset. Si se recarga la configuración con `SIGHUP`, no se crea una segunda corrutina para un archivo que ya se está siguiendo: solo se agregan los archivos nuevos y se cancelan los que se quitaron.

### El archivo crece mientras se lee

Leo hasta el final del archivo y, si la última línea todavía no terminó en `\n` (el servicio la está escribiendo), no la envío: la guardo en un buffer y la completo en la próxima lectura. El offset solo avanza hasta el final de la última línea completa, así que nunca se pierde ni se corta una línea.

### Rotación de archivos

Herramientas como `logrotate` renombran el archivo y crean uno nuevo con el mismo nombre. Para detectarlo comparo el inodo del archivo que tengo abierto con el del nombre en el directorio. Si cambió, **primero termino de leer el archivo viejo** (puede tener líneas escritas justo antes de rotar) y después abro el nuevo desde el principio. Si el tamaño es menor que mi offset, el archivo fue truncado y vuelvo a leer desde el inicio.

### Duplicados por reintentos de envío

Cada evento lleva un identificador único armado por el agente: máquina, archivo, inodo y offset de la línea. El colector confirma (ack) los eventos que ya encoló, y el agente solo descarta de su buffer los confirmados. Si se corta la conexión antes de la confirmación, el agente reenvía, y puede llegar un evento repetido. Eso se resuelve en la base: el identificador tiene una restricción `UNIQUE`, así que el duplicado se descarta. Es una entrega *al menos una vez* con operaciones idempotentes.

## Riesgos en el colector

### Muchos agentes enviando a la vez

El colector tiene una corrutina por conexión, pero todas corren en el mismo hilo y solo se alternan en los `await`. Las operaciones sobre el estado compartido (agregar un suscriptor, poner un evento en la cola) no tienen ningún `await` en el medio, así que no pueden quedar a medias y no necesitan lock.

### Integridad de las escrituras

El colector no escribe en la base: solo lo hacen los workers de ingesta. Cada lote se inserta en **una transacción**, con `INSERT ... ON CONFLICT DO NOTHING` sobre el identificador único. Si un worker muere a mitad de un lote, la transacción no se confirma y el lote se reprocesa completo, sin dejar datos a medias ni duplicados.

### Las búsquedas no interfieren con la recepción

La recepción y las consultas van por caminos separados: los eventos se encolan en la cola `ingesta` y las búsquedas y reportes en la cola `consultas`, atendidas por workers distintos. Una búsqueda pesada ocupa a un worker de consultas, pero no frena la recepción en el colector ni el guardado de los lotes.

### Las alertas no se procesan dos veces

Una regla como "más de N `ERROR` de una máquina en un minuto" depende de eventos que pueden llegar en lotes distintos, procesados en paralelo por distintos workers. Por eso la regla no cuenta sobre el lote en memoria: después de guardar el lote, el worker cuenta en la base los errores de esa máquina en la ventana de tiempo. La alerta se registra con una clave única (máquina, regla, inicio de la ventana) e `INSERT ... ON CONFLICT DO NOTHING`: si dos workers detectan la misma alerta, o si una tarea se reintenta, queda registrada una sola vez.

## Dónde sí haría falta un lock

En asyncio el cambio de tarea solo ocurre en un `await`. Necesitaría un `asyncio.Lock` si una sección crítica tuviera que leer un estado compartido, hacer un `await` y después modificarlo, porque en ese `await` otra corrutina podría cambiar el estado. En este diseño evito ese caso: las secciones que tocan estado compartido no esperan nada, y lo que sí espera (red, base de datos, autenticación) trabaja con datos propios de cada conexión o de cada tarea.
