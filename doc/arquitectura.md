# Arquitectura

## Diagrama

```mermaid
flowchart LR
    subgraph MA["Máquina monitoreada A"]
        FA[("archivos .log")] -.-> AA["Agente<br/>(1 proceso, asyncio)"]
    end

    subgraph MB["Máquina monitoreada B"]
        FB[("archivos .log")] -.-> AB["Agente<br/>(1 proceso, asyncio)"]
    end

    subgraph SC["Servidor central"]
        subgraph COL["Colector (proceso principal)"]
            EL["Event loop asyncio<br/>una corrutina por conexión"]
            Q["Cola interna<br/>(asyncio.Queue)"]
            LT["Tarea de lotes"]
            EL -- "eventos" --> Q
            Q --> LT
        end
        AUT["Autenticador<br/>(proceso aparte)"]
        R[("Redis<br/>colas: ingesta / consultas")]
        DB[("PostgreSQL")]
        EL <-- "multiprocessing.Pipe" --> AUT
    end

    subgraph M1["Máquina de workers 1"]
        WI["Workers de ingesta<br/>guardar_lote, evaluar_alertas"]
    end

    subgraph M2["Máquina de workers 2"]
        WC["Workers de consultas<br/>buscar, generar_reporte"]
    end

    CLI["Cliente CLI<br/>(tail / buscar / reporte / alertas)"]
    U(["Usuario / sistema"])

    AA <-- "TCP: JSON por línea<br/>eventos, heartbeat, ack" --> EL
    AB <-- "TCP: JSON por línea<br/>eventos, heartbeat, ack" --> EL
    CLI <-- "TCP: JSON por línea" --> EL
    LT -- "encola lotes" --> R
    EL -- "encola consultas" --> R
    R -- "cola ingesta" --> WI
    R -- "cola consultas" --> WC
    WI -- "SQL" --> DB
    WC -- "SQL" --> DB
    U -. "SIGHUP / SIGTERM" .-> AA
    U -. "SIGTERM" .-> COL
```

Cada máquina monitoreada corre un agente, que es un solo proceso. En el servidor central corren el colector, el autenticador, Redis y PostgreSQL. Los workers pueden correr en otras máquinas, porque solo necesitan llegar a Redis y a PostgreSQL; cada tipo de worker consume su propia cola.

## Conexiones y mecanismos

| Desde → hacia | Mecanismo | Formato |
|---|---|---|
| Agente → colector | Socket TCP | JSON por línea, delimitado con `\n`: saludo con credenciales, eventos y heartbeat |
| Colector → agente | El mismo socket TCP | JSON por línea: resultado de la autenticación y confirmación (ack) de los eventos recibidos |
| Cliente ↔ colector | Socket TCP | JSON por línea: saludo con credenciales, pedidos y respuestas, líneas en vivo |
| Colector ↔ autenticador | `multiprocessing.Pipe` (IPC entre procesos) | Diccionario de Python: usuario y credencial; respuesta aceptado o rechazado |
| Corrutinas receptoras → tarea de lotes | `asyncio.Queue` (dentro del colector) | Diccionario de Python con el evento |
| Colector → workers | Colas de Celery en Redis (`ingesta` y `consultas`) | Tarea con argumentos serializados en JSON |
| Workers → base de datos | Conexión a PostgreSQL | SQL |
| Usuario o sistema → agente y colector | Señales `SIGHUP` (recargar configuración) y `SIGTERM` (cierre ordenado) | — |

## Dónde corre cada nodo

- **Agente**: un proceso en cada máquina monitoreada. Tiene una corrutina por archivo que sigue y una corrutina que envía los eventos al colector; si la conexión se cae, retiene los eventos y reintenta.
- **Colector**: un proceso con un event loop de asyncio, en el servidor central. Atiende a todos los agentes y clientes, y es el único dueño de las conexiones y de la lista de suscriptores.
- **Autenticador**: un proceso hijo del colector, en el servidor central. Es el único que accede al archivo de credenciales.
- **Redis**: servicio aparte (contenedor), broker de Celery con las colas `ingesta` y `consultas`.
- **Workers de ingesta**: uno o más procesos (o contenedores) que consumen la cola `ingesta`. Pueden estar en una máquina dedicada.
- **Workers de consultas**: uno o más procesos (o contenedores) que consumen la cola `consultas`. Pueden estar en otra máquina.
- **PostgreSQL**: servicio aparte (contenedor) con las líneas, las alertas y los reportes.
- **Cliente CLI**: se ejecuta en la máquina del usuario cuando quiere consultar.
