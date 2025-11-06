# ADR 002 – Elegir mecanismo de sincronización de bases de datos multi-nube

Date: 2024-01-XX  
Status: Accepted

## Context

Este es uno de los problemas más complejos que tenemos que resolver. Necesitamos mantener sincronizadas dos bases de datos (una relacional y una NoSQL) entre Azure y AWS. La cosa es que no podemos perder datos cuando hagamos failover, y la sincronización tiene que ser segura porque estamos moviendo datos sensibles entre nubes públicas.

El caso de estudio es claro: no puede haber pérdida de datos. Además, la sincronización tiene que ser casi en tiempo real porque si tardamos mucho, cuando hagamos failover vamos a perder información importante. Y todo esto tiene que pasar sin que la aplicación se dé cuenta, porque si la sincronización afecta el rendimiento, los usuarios van a notar que la aplicación va lenta.

Investigamos varias opciones. Podríamos hacer backups periódicos, pero eso significaría perder datos si falla la nube principal entre backups. También podríamos hacer replicación síncrona, pero eso haría que cada escritura sea más lenta porque tiene que esperar a que se replique en ambas nubes.

## Decision

Decidimos usar **CDC (Change Data Capture)** que básicamente captura todos los cambios que se hacen en la base de datos y los replica en tiempo real. Para esto, usamos **Apache Kafka** como un bus de eventos que se encarga de mover los cambios entre las nubes.

Para la base de datos relacional, usamos una base de datos estándar (PostgreSQL o MySQL) que corre en ambas nubes (Azure Database para PostgreSQL y Amazon RDS PostgreSQL), y usamos servicios de migración genéricos que funcionan con cualquier base de datos estándar. Para la NoSQL, usamos una abstracción que permite usar cualquier base de datos NoSQL compatible (MongoDB, Cassandra, etc.) y sincronizamos hacia ambas nubes a través de Kafka, sin depender de servicios específicos como Cosmos DB o DynamoDB.

Lo importante es que toda la sincronización está encriptada. Usamos TLS/SSL para los datos en tránsito (cuando se mueven entre nubes) y encriptación en reposo (cuando están guardados en cada nube). Esto cumple con el requisito del caso de estudio de tener sincronización segura.

La arquitectura funciona así: cuando hay un cambio en la base de datos de Azure, se captura con CDC, se envía a Kafka (encriptado), y Kafka lo replica hacia la base de datos de AWS. Todo esto pasa en segundos, así que la pérdida de datos es mínima.

## Consequences

- **Positivas:**
  - La sincronización es casi instantánea, así que cuando hagamos failover solo perdemos unos segundos de datos como máximo.
  - La arquitectura es escalable, si crece el volumen de datos, Kafka puede manejarlo.
  - Si algo falla en el proceso de sincronización, no afecta a la aplicación principal porque están separados.
  - Funciona tanto para bases de datos relacionales como NoSQL, así que cubrimos ambos casos.
  - La seguridad está garantizada con encriptación end-to-end, así que cumplimos con los requisitos.

- **Negativas:**
  - Esto es bastante complejo. Necesitamos gente que entienda CDC y Kafka, y eso no es trivial.
  - Los costos se suman: tenemos que pagar por Kafka, por los servicios de CDC, por el encriptado, etc.
  - En NoSQL puede haber "eventual consistency", lo que significa que a veces puede haber pequeños desfases entre lo que está en una nube y lo que está en la otra.
  - Si hay conflictos (por ejemplo, se escribe en ambas nubes al mismo tiempo), tenemos que resolverlos y eso puede ser complicado.
  - La latencia de red entre Azure y AWS puede afectar qué tan rápido se sincroniza todo.
  - El encriptado y desencriptado agrega overhead, así que puede ser un poco más lento.
