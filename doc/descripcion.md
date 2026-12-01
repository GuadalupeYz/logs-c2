# Descripción de la propuesta

## Qué problema resuelvo

Cuando hay varias máquinas corriendo servicios, cada una genera sus propios archivos de log. Revisarlos implica entrar máquina por máquina, y cuando algo falla es difícil ver qué pasó en todas al mismo tiempo.

Mi sistema centraliza esos logs: los recolecta de todas las máquinas en tiempo real, permite verlos en vivo y buscarlos desde un solo lugar, y avisa cuando aparece algo grave (por ejemplo, una línea con `ERROR` o `CRITICAL`).

## Entidades y quién le habla a quién

- **Agente**: corre uno en cada máquina que quiero monitorear. Lee los archivos de log a medida que crecen (como `tail -f`) y envía cada línea nueva al colector por TCP.
- **Colector**: es el servidor central. Recibe las líneas de todos los agentes, se las reenvía en vivo a los clientes que estén suscriptos y encola el trabajo pesado para los workers.
- **Workers de Celery**: toman las tareas encoladas por el colector. Guardan las líneas en la base de datos por lotes, evalúan reglas de alerta y generan reportes.
- **Cliente de consulta**: una herramienta de línea de comandos. Se conecta al colector para ver un "tail -f remoto" filtrado (por máquina, por archivo o por nivel), o para pedir búsquedas y reportes.
- **Redis**: broker de Celery, donde vive la cola de tareas.
- **PostgreSQL**: base de datos donde quedan guardadas las líneas, las alertas y los reportes.

El flujo general es: **agente → colector → (clientes en vivo) y (cola → workers → base de datos)**.

## Dónde hay concurrencia, paralelismo y comunicación asincrónica

| Requisito | Dónde lo uso | Por qué lo necesita el problema |
|---|---|---|
| Sockets con múltiples clientes concurrentes | Colector | Tiene muchos agentes y clientes conectados a la vez, con conexiones persistentes. Uso un protocolo propio sobre TCP: un mensaje JSON por línea, delimitado con `\n`. |
| Asincronismo de I/O | Colector | Las conexiones pasan casi todo el tiempo esperando datos. Con un event loop de asyncio atiendo cientos de conexiones en un solo hilo, sin crear un thread por cliente. |
| Mecanismos de IPC | Agente | Separo el agente en dos procesos: un lector que sigue los archivos y un emisor que envía al colector, comunicados por una `multiprocessing.Queue`. Así, si se cae la red, la lectura no se frena y las líneas se acumulan en un buffer hasta que vuelva la conexión. Uso señales para controlarlo: `SIGHUP` recarga la configuración y `SIGTERM` hace un cierre limpio, vaciando el buffer antes de salir. |
| Cola de tareas distribuidas | Colector → workers de Celery | Escribir en la base, evaluar alertas y armar reportes son tareas que no pueden bloquear el event loop del colector. Encolándolas en Celery el colector sigue respondiendo, y si la carga crece puedo sumar workers, incluso en otras máquinas. |
| Parseo de argumentos | Agente, colector y cliente | Cada componente se configura por línea de comandos: puertos, dirección del colector, archivos a vigilar, filtros. |

En resumen: la **concurrencia** está en el colector (muchas conexiones en un event loop), el **paralelismo** en el agente (dos procesos) y en los workers de Celery (varios procesos o máquinas), y la **comunicación asincrónica** entre el colector y los workers pasa por la cola en Redis.

## Alcance

**Mínimo:**

- Agente con lector y emisor en procesos separados.
- Colector asyncio que acepta agentes y clientes.
- Workers que guardan las líneas en PostgreSQL y generan alertas.
- Cliente CLI para el tail remoto y las búsquedas.

**Extras, si el alcance lo permite:**

- Despliegue de todo el sistema con Docker Compose.
- Dashboard web para ver logs y alertas.
- Compresión de logs viejos como tarea periódica.
