# Arquitectura

## Diagrama

```mermaid
flowchart LR
    subgraph MA["Máquina A"]
        LA["Lector<br/>(proceso)"] -- "multiprocessing.Queue" --> EA["Emisor<br/>(proceso)"]
        FA[("archivos .log")] -.-> LA
    end

    subgraph MB["Máquina B"]
        LB["Lector<br/>(proceso)"] -- "multiprocessing.Queue" --> EB["Emisor<br/>(proceso)"]
        FB[("archivos .log")] -.-> LB
    end

    subgraph SC["Servidor central"]
        C["Colector<br/>(asyncio)"]
        R[("Redis<br/>cola de Celery")]
        W["Workers Celery<br/>(procesos)"]
        DB[("PostgreSQL")]
    end

    CLI["Cliente CLI<br/>(tail remoto / búsquedas)"]
    U(["Usuario"])

    EA -- "TCP: JSON por línea" --> C
    EB -- "TCP: JSON por línea" --> C
    CLI <-- "TCP: JSON por línea" --> C
    C -- "encola tareas" --> R
    R -- "consumen tareas" --> W
    W -- "SQL" --> DB
    U -. "SIGHUP / SIGTERM" .-> LA
    U -. "SIGHUP / SIGTERM" .-> LB
```

Cada máquina monitoreada corre un agente compuesto por dos procesos. El colector, Redis, los workers y la base de datos corren en el servidor central, aunque los workers podrían estar en otras máquinas porque solo necesitan llegar a Redis y a PostgreSQL.

## Conexiones y mecanismos

| Desde → hacia | Mecanismo | Formato |
|---|---|---|
| Lector → emisor | `multiprocessing.Queue` (IPC entre procesos) | Diccionario de Python con la línea y sus metadatos |
| Agente → colector | Socket TCP | JSON por línea, delimitado con `\n` |
| Cliente → colector | Socket TCP | JSON por línea, delimitado con `\n` |
| Colector → workers | Cola de Celery en Redis | Tarea con argumentos serializados en JSON |
| Workers → base de datos | Conexión a PostgreSQL | SQL |
| Usuario → agente | Señales `SIGHUP` (recargar configuración) y `SIGTERM` (cierre limpio) | — |

## Dónde corre cada nodo

- **Lector**: proceso del agente, en cada máquina monitoreada. Sigue los archivos de log y pone cada línea nueva en la cola.
- **Emisor**: otro proceso del agente, en la misma máquina. Saca las líneas de la cola y las envía al colector; si la conexión se cae, las retiene y reintenta.
- **Colector**: un proceso con un event loop de asyncio, en el servidor central. Atiende a todos los agentes y clientes.
- **Redis**: servicio aparte (contenedor), broker de Celery.
- **Workers de Celery**: uno o más procesos (o contenedores), que se pueden escalar según la carga.
- **PostgreSQL**: servicio aparte (contenedor) con las líneas, las alertas y los reportes.
- **Cliente CLI**: se ejecuta en la máquina del usuario cuando quiere consultar.
