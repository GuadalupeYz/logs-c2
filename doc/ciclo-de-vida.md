# Ciclo de vida y gestión de recursos

Cada componente tiene un ciclo de vida definido: qué recursos toma al arrancar, cómo los libera al terminar y qué hace cuando algo falla. El objetivo es que ninguna desconexión ni caída deje sockets, archivos o procesos abiertos, y que no se pierdan eventos que ya fueron recibidos.

## Ciclo de vida de una conexión en el colector

Cada agente o cliente que se conecta pasa por estos estados:

| Estado | Qué pasa | Recursos |
|---|---|---|
| **Conectando** | El colector acepta la conexión TCP y crea una corrutina para atenderla. | Se crea el socket y su `reader`/`writer`. |
| **Autenticando** | Lee el saludo con las credenciales y se las pasa al autenticador por el `Pipe`. Si no llega el saludo en pocos segundos o las credenciales son inválidas, cierra la conexión. | Ninguno nuevo. |
| **Activa** | Si es un agente, recibe eventos y los confirma; si es un cliente, recibe sus pedidos y le reenvía las líneas que coinciden con su filtro. | Se registra en la lista de agentes o de suscriptores. |
| **Desconectada** | Se cerró por cualquier motivo. | En un bloque `finally` se cierra el socket y se quita la conexión del registro. |

Como la liberación está en un `finally`, se ejecuta siempre: tanto si el otro extremo cerró de forma normal como si hubo un error o si la tarea fue cancelada durante el apagado.

## Desconexión de un agente

### Cómo la detecta el colector

- **Cierre normal**: la lectura devuelve vacío, porque el agente cerró la conexión.
- **Corte abrupto**: aparece un error de conexión (`ConnectionResetError` o `BrokenPipeError`).
- **Conexión muerta sin aviso**: si la máquina del agente se apaga o se cae la red, el colector puede no enterarse nunca por TCP. Por eso el agente manda un **heartbeat** cada 10 segundos, y el colector cierra la conexión si pasan 30 segundos sin recibir nada.

### Qué libera

Al detectar la desconexión, la corrutina del agente sale de su bucle y el `finally` cierra el socket y quita al agente del registro de conectados. Los eventos que ya había recibido y confirmado ya están en la cola interna o en Celery, así que no se pierden.

### Cómo se reconecta

El agente reintenta conectarse con **espera exponencial** (1, 2, 4, 8 segundos, hasta un máximo), para no saturar al colector si está caído. Al reconectarse se vuelve a autenticar y reenvía los eventos que todavía no tenían confirmación. Si el colector todavía tenía registrada una conexión vieja con el mismo nombre de máquina (porque no detectó el corte), la reemplaza por la nueva y cierra la vieja.

## Limpieza de conexiones inactivas

Una conexión que no envía nada durante 30 segundos se cierra, sea un agente sin heartbeat o un cliente que dejó de responder. Para los clientes que reciben líneas en vivo, si su cola de salida se llena porque no leen al ritmo en que llegan las líneas, se descartan líneas solo para ese cliente, sin frenar al resto del sistema.

## Qué pasa si se cae el colector

El agente detecta el corte, sigue leyendo los archivos y acumula los eventos en su buffer, que tiene un tamaño máximo para no agotar la memoria. Reintenta conectarse con espera exponencial y, cuando el colector vuelve, reenvía todo lo que no había sido confirmado. Si algún evento llega dos veces, la base lo descarta por su identificador único.

El colector confirma un evento solo cuando ya lo encoló en Redis, que está fuera del colector. Así, si el colector se cae, ningún evento confirmado se pierde: o ya está en Redis, o el agente lo va a reenviar.

## Apagado ordenado del colector

Ante `SIGTERM` o `SIGINT`, el colector:

1. Deja de aceptar conexiones nuevas.
2. Vacía la cola interna y encola en Celery el último lote, aunque no esté completo.
3. Confirma a los agentes los eventos encolados y cierra todas las conexiones.
4. Le pide al autenticador que termine, espera a que salga y cierra el `Pipe`.
5. Termina el proceso.

Las señales las recibe el event loop, que ejecuta el apagado entre tareas, en un momento seguro. Los eventos que el colector recibió pero todavía no confirmó, el agente los reenvía al próximo colector que arranque.

## Apagado ordenado del agente

Ante `SIGTERM` o `SIGINT`, el agente:

1. Deja de leer los archivos y guarda en disco el offset de cada uno.
2. Intenta enviar los eventos pendientes, con un tiempo máximo para no quedar colgado si el colector no responde.
3. Cierra los archivos y el socket.

Si quedan eventos sin enviar, no se pierden: como el offset guardado corresponde al último evento confirmado, al volver a arrancar el agente los lee y los envía de nuevo.

Con `SIGHUP` el agente recarga su configuración: empieza a seguir los archivos nuevos y deja de seguir (cerrándolos) los que se quitaron, sin reiniciarse.

## Recuperación ante caídas inesperadas

| Qué se cae | Qué pasa | Cómo se recupera |
|---|---|---|
| Un agente | El colector detecta la desconexión y libera sus recursos. | Al reiniciarse, el agente retoma desde los offsets guardados. |
| El colector | Los agentes acumulan eventos en su buffer. | Al volver, los agentes se reconectan y reenvían lo no confirmado. |
| El autenticador | El colector detecta que el proceso terminó. | Lo vuelve a lanzar; mientras tanto, las conexiones nuevas esperan. |
| Un worker de Celery | Su tarea queda sin confirmar en Redis. | Con `acks_late`, otro worker la toma; como las tareas son idempotentes, no se duplican datos. |
| Redis o PostgreSQL | Las tareas no pueden encolarse o ejecutarse. | Los workers reintentan con espera exponencial; el colector no confirma eventos que no pudo encolar, así que los agentes los retienen. |
