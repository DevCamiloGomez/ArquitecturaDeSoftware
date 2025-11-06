# ADR 004 – Elegir estrategia de almacenamiento de archivos multi-nube

Date: 2024-01-XX  
Status: Accepted

## Context

El sistema actualmente usa block storage para guardar archivos, pero eso no funciona bien para nuestro caso multi-nube. Block storage es como un disco duro virtual que está atado a una instancia específica, así que si cambiamos de nube, esos archivos no se mueven automáticamente.

Necesitamos que los archivos estén disponibles en ambas nubes para que cuando hagamos failover, los usuarios puedan seguir accediendo a sus archivos sin problemas. También necesitamos redundancia y backup, porque si perdemos los archivos, es un desastre. Y obviamente, el acceso tiene que ser rápido desde cualquier nube que esté activa.

El problema con block storage es que es difícil de replicar entre nubes. Tendríamos que hacer backups manuales constantemente, lo cual es lento, propenso a errores, y no es automático. Además, cada proveedor tiene su propia forma de manejar block storage, así que crearíamos vendor lock-in.

## Decision

Decidimos cambiar de block storage a **object storage**. Object storage es como un almacén de archivos en la nube donde puedes guardar cualquier cosa y accederla desde cualquier lugar. Es más flexible y está diseñado para ser accesible desde múltiples lugares.

Usamos **Azure Blob Storage** como el almacenamiento primario y **Amazon S3** como secundario. Configuramos replicación asíncrona cross-cloud, lo que significa que cuando se guarda un archivo en Azure, automáticamente se copia a AWS (aunque puede tardar unos segundos o minutos).

Para evitar vendor lock-in, creamos una capa de abstracción (un wrapper) que nos permite acceder a los archivos sin importar si están en Azure o AWS. Así, si queremos cambiar de proveedor en el futuro, solo cambiamos el wrapper, no todo el código de la aplicación.

Para hacer el acceso más rápido, usamos CDN (Content Delivery Network). Usamos Azure CDN cuando Azure es la nube activa, y CloudFront cuando AWS es la activa. Esto hace que los archivos se sirvan desde servidores cercanos a los usuarios, así que la velocidad es mejor.

La replicación es asíncrona, lo que significa que puede haber un pequeño delay (menos de un minuto típicamente) entre cuando se guarda en una nube y cuando está disponible en la otra. Esto es aceptable porque es mejor que no tener replicación en absoluto.

## Consequences

- **Positivas:**
  - Los archivos están disponibles en ambas nubes, así que el failover es transparente para los usuarios.
  - Object storage escala infinitamente, no tenemos que preocuparnos por quedarnos sin espacio.
  - Los costos son predecibles porque pagamos por lo que usamos (pay-per-use).
  - El acceso es rápido gracias al CDN, sin importar desde qué nube se acceda.
  - Si hay conflictos o alguien borra un archivo por error, podemos recuperarlo porque object storage tiene versionado.

- **Negativas:**
  - Migrar de block storage a object storage requiere trabajo de desarrollo, no es algo que se haga en un día.
  - Si hay archivos muy grandes, la replicación inicial puede tardar bastante.
  - Pagamos almacenamiento duplicado (una copia en cada nube), así que los costos se duplican.
  - Necesitamos mantener la abstracción actualizada, lo cual es trabajo adicional.
  - A veces puede haber "eventual consistency", lo que significa que si alguien accede muy rápido después de guardar, podría ver una versión antigua del archivo (aunque esto es raro).
