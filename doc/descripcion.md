# Descripción de la propuesta

## Qué problema resuelvo

Cuando hay varias máquinas corriendo servicios, cada una genera sus propios archivos de log. Revisarlos implica entrar máquina por máquina, y cuando algo falla es difícil ver qué pasó en todas al mismo tiempo.

Mi sistema centraliza esos logs: los recolecta de todas las máquinas en tiempo real, permite verlos en vivo y buscarlos desde un solo lugar, y avisa cuando aparece algo grave (por ejemplo, una línea con `ERROR` o `CRITICAL`).

## Entidades y quién le habla a quién

- **Agente**: corre uno en cada máquina que quiero monitorear. Es un solo proceso que sigue los archivos de log a medida que crecen (como `tail -f`) y envía cada línea nueva al colector por TCP.
- **Colector**: es el servidor central. Recibe las líneas de todos los agentes, se las reenvía en vivo a los clientes suscriptos y encola en Celery el trabajo de guardar, analizar y consultar.
- **Autenticador**: un proceso aparte dentro del servidor central. Verifica las credenciales de cada agente y cada cliente que se conecta.
- **Workers de Celery**: toman las tareas encoladas por el colector. Guardan las líneas en la base de datos por lotes, evalúan reglas de alerta y resuelven búsquedas y reportes.
- **Cliente de consulta**: una herramienta de línea de comandos. Se conecta al colector para ver un "tail -f remoto" filtrado (por máquina, por archivo o por nivel), o para pedir búsquedas y reportes.
- **Redis**: broker de Celery, donde viven las colas de tareas.
- **PostgreSQL**: base de datos donde quedan guardadas las líneas, las alertas y los reportes.

El flujo general es: **agente → colector (que consulta al autenticador) → (clientes en vivo) y (cola → workers → base de datos)**.

## Dos tipos de concurrencia

Distingo dos problemas distintos, que resuelvo con mecanismos distintos:

- **Concurrencia de I/O**: atender las conexiones de muchos agentes y clientes al mismo tiempo. Estas conexiones pasan casi todo el tiempo esperando datos, así que no necesitan varios núcleos: necesitan no bloquearse. Lo resuelvo con **asyncio** en el colector (y también en el agente, que sigue varios archivos y una conexión a la vez).
- **Paralelismo de procesamiento**: guardar, analizar y consultar muchos eventos a la vez. Esto sí consume CPU y tiempo de base de datos, así que lo resuelven los **workers de Celery**: varios procesos que corren en paralelo, incluso en otras máquinas.

Entre los dos hay una **cola de eventos**: el colector recibe y encola, los workers procesan. Así la recepción nunca espera al procesamiento.

## Cómo se organiza el colector por dentro

- **Event loop de asyncio**: acepta las conexiones, atiende una corrutina por agente o cliente y reenvía las líneas en vivo. Es el único dueño de las conexiones y de la lista de clientes suscriptos, así que no necesita locks para ellas.
- **Cola interna (`asyncio.Queue`)**: las corrutinas que reciben ponen ahí los eventos, y una tarea aparte los agrupa en lotes y los encola en Celery. Separa la recepción del envío a Celery.
- **Proceso autenticador**: corre aparte y se comunica con el colector por un `multiprocessing.Pipe`. El colector le pasa las credenciales de cada conexión nueva y recibe si se acepta o se rechaza.

## Dónde está cada requisito y por qué

| Requisito | Dónde lo uso | Por qué lo necesita el problema |
|---|---|---|
| Sockets con múltiples clientes concurrentes | Colector | Tiene muchos agentes y clientes conectados a la vez, con conexiones persistentes. Uso un protocolo propio sobre TCP: un mensaje JSON por línea, delimitado con `\n`. |
| Asincronismo de I/O | Colector y agente | En el colector, las conexiones pasan casi todo el tiempo esperando: con un event loop atiendo cientos en un solo hilo, sin un thread por cliente. En el agente, sigo varios archivos y mantengo la conexión con el colector a la vez, sin crear procesos ni hilos. |
| Mecanismos de IPC | Colector ↔ autenticador | Verificar una contraseña con un hash lento a propósito (PBKDF2) consume CPU: dentro del colector frenaría a todas las conexiones. En un proceso aparte corre en paralelo, y además solo ese proceso accede al archivo de credenciales. Se comunican por un `Pipe`. También uso señales para controlar el agente y el colector. |
| Cola de tareas distribuidas | Colector → workers de Celery | Guardar en la base, evaluar alertas y armar reportes no puede bloquear la recepción. Encolándolo en Celery el colector sigue respondiendo, y si la carga crece sumo workers, incluso en otras máquinas. |
| Parseo de argumentos | Agente, colector y cliente | Cada componente se configura por línea de comandos: puertos, dirección del colector, archivos a vigilar, filtros. |

## Workers en distintas máquinas

Separo las tareas en dos colas de Celery:

- **`ingesta`**: guardar los lotes y evaluar alertas. Son muchas tareas y cortas.
- **`consultas`**: búsquedas y reportes. Son pocas, pero pesadas.

Cada tipo de worker puede correr en una máquina distinta y escalarse por separado. Así una búsqueda pesada no demora el guardado de los logs que llegan en tiempo real.

## Alcance

**Mínimo:**

- Agente de un solo proceso con asyncio, con reconexión y sin pérdida de líneas.
- Colector asyncio que acepta agentes y clientes autenticados.
- Proceso autenticador comunicado por IPC.
- Workers de ingesta y de consultas que guardan en PostgreSQL, generan alertas y responden búsquedas.
- Cliente CLI para el tail remoto y las búsquedas.

**Extras, si el alcance lo permite:**

- Despliegue de todo el sistema con Docker Compose.
- Dashboard web para ver logs y alertas.
- Compresión de logs viejos como tarea periódica.

## Cambios respecto de la primera versión

Después de la devolución del profesor:

- **Agente en un solo proceso**: en la primera versión lo separaba en un proceso lector y uno emisor unidos por una `multiprocessing.Queue`. Leer archivos y enviar por red son tareas de I/O livianas que no necesitan ejecutarse en paralelo, así que el IPC quedaba forzado. Ahora el agente es un único proceso con asyncio.
- **Organización interna del colector**: ahora distingo la concurrencia de I/O (asyncio) del paralelismo de procesamiento (workers de Celery), con una cola de eventos entre la recepción y el procesamiento.
- **Autenticación**: agregué un proceso autenticador, que es donde el IPC tiene una justificación real.
- **Workers por tipo de tarea**: separé las colas de ingesta y de consultas para que cada tipo pueda correr en máquinas distintas.
