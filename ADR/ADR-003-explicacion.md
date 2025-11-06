# Explicación Detallada: ADR 003 – Estrategia de Monitoreo y Mecanismo de Failover

## Propósito de esta Explicación

Este documento proporciona una explicación detallada del ADR-003 para facilitar la defensa durante la socialización. Explica cómo detectamos fallos, cómo funciona el failover automático y manual, y cómo garantizamos que el sistema responda rápidamente.

## ¿Por qué esta Decisión es Crítica?

El objetivo del caso de estudio es tener **mínimo downtime** cuando falla la nube principal. Sin un buen sistema de monitoreo y failover, no podemos cumplir con este requisito. Esta decisión define cómo detectamos problemas y cómo respondemos a ellos.

## Contexto Detallado

### El Problema del Monitoreo Interno

Si solo monitoreamos desde dentro de la nube principal, cuando toda la nube se cae (por un desastre, por ejemplo), nuestros sistemas de monitoreo también se caen. No podemos detectar el problema porque no tenemos manera de saberlo desde afuera. Por eso **necesitamos monitoreo externo**.

### Health Checks Externos

Los health checks externos son servicios que corren desde ubicaciones diferentes (no en nuestras nubes) y constantemente verifican si nuestros servicios responden. Ejemplos: Pingdom, UptimeRobot, o podemos crear nuestros propios.

**Cómo funciona**: Cada 30 segundos (o el intervalo que configuremos), el health check hace una petición **HTTP** (HyperText Transfer Protocol - protocolo de comunicación web, el mismo que usa tu navegador para acceder a páginas web) a nuestro servicio. Si responde correctamente, todo está bien. Si falla 3 veces seguidas, sabemos que hay un problema real.

### Failover Automático vs Manual

- **Automático**: Para desastres. Cuando detectamos que la nube principal falló, automáticamente cambiamos a la secundaria. Esto es rápido y no requiere intervención humana.

- **Manual**: Para situaciones donde la nube funciona pero no cumple con requisitos (por ejemplo, problemas de compliance, cambios de políticas, etc.). Un operador evalúa la situación y decide hacer failover.

### El Mecanismo de DNS

El failover funciona cambiando el **DNS** (Domain Name System - Sistema de Nombres de Dominio). Cuando alguien accede a nuestra aplicación usando un nombre (como www.miapp.com), el navegador primero consulta el DNS para convertir ese nombre en una dirección IP (como 192.168.1.1). El DNS es como una "guía telefónica" de internet que traduce nombres a direcciones. Cambiando el DNS, redirigimos el tráfico a la nube secundaria.

**TTL (Time To Live - Tiempo de Vida)**: Mantenemos el TTL bajo (60 segundos) para que el cambio sea rápido. TTL es cuánto tiempo los navegadores y servidores guardan la respuesta del DNS en caché (memoria temporal). Si es bajo, el cambio se propaga más rápido porque los navegadores consultan el DNS más frecuentemente.

### Service Mesh para Visibilidad Interna

**¿Qué es un Service Mesh?** Un Service Mesh es una capa de infraestructura que gestiona la comunicación entre **microservicios** (pequeñas aplicaciones independientes que trabajan juntas). Es como un "controlador de tráfico" que supervisa todas las comunicaciones entre servicios.

**Istio** (o Linkerd) es una implementación de Service Mesh que nos da visibilidad de cómo se comunican los microservicios entre sí. Podemos ver **métricas** (medidas de rendimiento como latencia - tiempo de respuesta, errores, y tráfico - cantidad de peticiones) en tiempo real. Esto nos ayuda a detectar problemas antes de que se conviertan en fallos completos.

### Grafana y Prometheus para Dashboards

**Prometheus** es un sistema de monitoreo que recolecta y almacena **métricas** (medidas de rendimiento como CPU, memoria, latencia, errores, etc.) de nuestros servicios. Es como un "contador" que registra todo lo que pasa en el sistema.

**Grafana** es una herramienta de visualización que toma las métricas de Prometheus y las muestra en **dashboards** (paneles visuales con gráficos, tablas, y alertas). Es como un "tablero de control" donde puedes ver el estado del sistema de un vistazo.

Agregamos datos de ambas nubes para tener una vista completa del sistema.

## Preguntas Comunes y Respuestas

### ¿Por qué no solo usar monitoreo interno?

Si solo monitoreamos desde dentro de la nube principal, cuando toda la nube se cae, no podemos detectarlo. Necesitamos monitoreo externo que funcione independientemente de nuestras nubes.

### ¿Cómo evitamos falsos positivos?

Validamos que el fallo sea real antes de hacer failover:
- El health check debe fallar 3 veces consecutivas
- Verificamos que el problema no sea solo de red
- Validamos que la nube secundaria esté funcionando correctamente

### ¿Qué pasa si el DNS tarda en propagarse?

El TTL bajo (60 segundos) ayuda, pero puede tomar algunos minutos. Para mitigar esto, también podemos usar múltiples puntos de entrada (CDN, load balancers) que responden más rápido.

### ¿Por qué no usar solo failover manual?

Para desastres, el failover manual es muy lento. Si alguien tiene que detectar el problema, evaluar la situación, y ejecutar el failover manualmente, pueden pasar minutos. El automático detecta y responde en menos de un minuto.

### ¿Cómo probamos que el failover funciona?

Implementamos pruebas regulares:
- **Pruebas automatizadas semanales**: Usamos **Chaos Engineering** (una práctica de ingeniería donde intencionalmente inyectamos fallos en el sistema para probar su resiliencia) con herramientas como Chaos Monkey o Gremlin para simular fallos y verificar que el failover funciona.
- **Pruebas manuales mensuales**: El equipo completo ejecuta un failover manual para practicar y validar los procedimientos.

## Cómo Defender esta Decisión

### Puntos Clave a Mencionar:

1. **Cumple con el objetivo de downtime mínimo**: Detectamos fallos en menos de un minuto y hacemos failover automáticamente.

2. **Monitoreo externo garantiza detección**: Incluso si toda la nube se cae, podemos detectarlo desde afuera.

3. **Flexibilidad**: Failover automático para desastres, manual para situaciones de compliance o políticas.

4. **Visibilidad completa**: Grafana y Prometheus nos dan dashboards con toda la información del sistema.

5. **Pruebas regulares**: Validamos continuamente que el failover funciona correctamente.

### Posibles Objeciones y Cómo Responderlas:

**"Los falsos positivos pueden causar failover innecesario"**
- Implementamos validación (3 fallos consecutivos, verificación de red, etc.) para minimizar esto. El trade-off vale la pena porque es mejor hacer un failover innecesario que no detectar un fallo real.

**"El DNS puede tardar en propagarse"**
- Usamos TTL bajo (60 segundos) y consideramos múltiples puntos de entrada. El downtime total sigue siendo mucho menor que sin failover automático.

**"Es complejo de configurar y mantener"**
- Sí, pero es necesario para cumplir con el requisito de downtime mínimo. Las herramientas (Grafana, Prometheus, Istio) son estándar de la industria y tienen buena documentación.

**"¿Por qué no usar solo los servicios de DNS de cada nube?"**
- Usamos Azure Traffic Manager y AWS Route 53, pero también necesitamos health checks externos porque los servicios de DNS de cada nube pueden no detectar problemas si la nube completa falla.

## Conclusión

Esta decisión es fundamental para cumplir con el objetivo de downtime mínimo. El monitoreo multi-capa (externo + interno) garantiza que detectemos problemas rápidamente, y el failover automático responde en menos de un minuto. La combinación de herramientas estándar (Grafana, Prometheus, Istio) con monitoreo externo y failover automático/manual nos da la flexibilidad y confiabilidad necesarias.
