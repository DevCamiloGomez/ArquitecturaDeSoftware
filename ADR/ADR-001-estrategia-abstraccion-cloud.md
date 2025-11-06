# ADR 001 – Elegir estrategia de abstracción cloud-agnostic

Date: 2024-01-XX  
Status: Accepted

## Context

Para nuestro proyecto de arquitectura multi-nube, tenemos el problema de que actualmente los microservicios están corriendo en modo serverless usando servicios nativos de cada proveedor de nube. Esto significa que si quisiéramos cambiar de nube, tendríamos que reescribir mucho código porque cada proveedor tiene sus propias APIs y formas de hacer las cosas. 

El caso de estudio nos pide que el sistema pueda correr en múltiples nubes públicas (AWS, Azure, GCP) sin depender de servicios específicos de cada una. Además, necesitamos mantener la funcionalidad serverless que ya tenemos, pero sin estar atados a un solo proveedor. La idea es que si Azure falla o no cumple con los requisitos, podamos cambiar a AWS sin tener que modificar todo el código de la aplicación.

## Decision

Después de investigar varias opciones, decidimos usar **Kubernetes** como nuestra capa de abstracción principal. Esto nos permite correr la misma aplicación en cualquier nube que soporte Kubernetes que son prácticamente todas. Para mantener las capacidades serverless, vamos a usar **Knative** que corre sobre Kubernetes y nos da esa funcionalidad sin depender de servicios nativos de cada nube.

Para la infraestructura como código, elegimos **Terraform** porque nos permite definir la misma infraestructura para diferentes nubes usando el mismo código, solo cambiando el proveedor. Y para empaquetar nuestras aplicaciones, usaremos **Helm Charts** que son como plantillas que funcionan en cualquier cluster de Kubernetes.

La idea es que Kubernetes corra en los servicios gestionados de cada nube (EKS en AWS, AKS en Azure, GKE en GCP) pero con la misma configuración, así que el comportamiento es idéntico sin importar dónde esté corriendo.

## Consequences

- **Positivas:**
  - Podemos mover la aplicación entre nubes sin cambiar ni una línea de código, lo cual es exactamente lo que necesitamos para el failover.
  - El código y la configuración son exactamente iguales en todas las nubes, así que no hay sorpresas.
  - Mantenemos la funcionalidad serverless gracias a Knative, así que no perdemos esa capacidad.
  - Kubernetes tiene una comunidad enorme y muchísima documentación, así que si tenemos problemas, hay recursos para resolverlos.
  - Los pipelines de CI/CD son uniformes, no tenemos que crear diferentes workflows para cada nube.

- **Negativas:**
  - Kubernetes no es fácil de aprender, así que el equipo va a tener que capacitarse y eso toma tiempo.
  - Los costos pueden ser más altos porque ahora tenemos que pagar por los nodos del cluster y el control plane, además de los servicios que corremos.
  - Necesitamos monitorear y mantener los clusters, lo cual es trabajo adicional que antes no teníamos.
  - Si algo se rompe en Kubernetes, necesitamos tener alguien que sepa cómo arreglarlo, y eso requiere expertise que puede ser costoso.
