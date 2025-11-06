# ADR 003 – Elegir estrategia de monitoreo y mecanismo de failover

Date: 2024-01-XX  
Status: Accepted

## Context

Para que el failover funcione correctamente, necesitamos detectar cuando algo falla en la nube principal y activar automáticamente el cambio a la nube secundaria. Pero también necesitamos poder activarlo manualmente cuando la nube no cumple con los requisitos (por ejemplo, si cambian las políticas de la empresa o hay problemas de compliance).

El caso de estudio dice que el downtime debe ser mínimo, y nuestro objetivo es menos de 5 minutos. Además, los usuarios no deberían notar el cambio, así que tiene que ser transparente. También necesitamos detectar diferentes tipos de fallos: que se caiga la infraestructura, que haya mucha latencia, que haya muchos errores, o problemas de compliance.

El problema es que si solo monitoreamos desde dentro de la nube principal, cuando toda la nube se cae, no vamos a poder detectarlo porque nuestros sistemas de monitoreo también estarían caídos. Por eso necesitamos monitoreo externo.

## Decision

Implementamos un sistema de monitoreo de varias capas. Para detectar fallos desde afuera, usamos **Health Checks externos** desde múltiples ubicaciones (como Pingdom o UptimeRobot) que constantemente están verificando si nuestros servicios responden. Si fallan varias veces seguidas, sabemos que hay un problema.

Para monitorear internamente, usamos **Service Mesh (Istio)** que nos da visibilidad de cómo están comunicándose los microservicios entre sí. Para tener una vista completa, usamos **Grafana y Prometheus** que agregan métricas de ambas nubes y nos muestran dashboards en tiempo real.

Para el failover, usamos **Azure Traffic Manager** como DNS primario y **AWS Route 53** como backup. Cuando detectamos un fallo, ejecutamos un script que cambia el DNS para que apunte a la nube secundaria. El TTL lo mantenemos bajo (60 segundos) para que el cambio sea rápido.

El failover automático funciona así: si los health checks fallan 3 veces consecutivas, validamos que el problema es real (para evitar falsos positivos), ejecutamos el script de failover, cambiamos el DNS, y redirigimos el tráfico. Todo esto toma menos de un minuto.

Para el failover manual, alguien puede ver el dashboard de Grafana, evaluar la situación, y si decide que hay que hacer failover (por ejemplo, por problemas de compliance), ejecuta el mismo script pero manualmente.

También implementamos pruebas regulares de failover para asegurarnos de que todo funciona. Hacemos pruebas automatizadas semanalmente usando herramientas de Chaos Engineering (como Chaos Monkey) que simulan fallos, y pruebas manuales mensuales con el equipo completo.

## Consequences

- **Positivas:**
  - Detectamos fallos muy rápido (menos de un minuto), así que podemos reaccionar antes de que el problema se agrave.
  - El failover automático no requiere que nadie esté pendiente, funciona solo.
  - Si necesitamos hacer failover manual por alguna razón (como compliance), podemos hacerlo fácilmente.
  - Tenemos visibilidad completa de todo el sistema, así que sabemos qué está pasando en todo momento.
  - El downtime se reduce significativamente, cumpliendo con nuestros objetivos.

- **Negativas:**
  - Las herramientas de monitoreo cuestan dinero (Pingdom, Grafana Cloud, etc.), así que aumenta el presupuesto.
  - Puede haber falsos positivos que causen un failover innecesario, lo cual también es un problema.
  - Mantener el DNS TTL bajo puede aumentar la latencia un poco, aunque el trade-off vale la pena.
  - Configurar todo esto es complejo y requiere mantenimiento constante.
  - Necesitamos hacer pruebas regulares para asegurarnos de que todo sigue funcionando, y eso toma tiempo del equipo.
