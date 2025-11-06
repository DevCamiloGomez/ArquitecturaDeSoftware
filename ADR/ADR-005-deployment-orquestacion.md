# ADR 005 – Elegir estrategia de deployment y orquestación multi-nube

Date: 2024-01-XX  
Status: Accepted

## Context

Uno de los requisitos más importantes del caso de estudio es que el código y la configuración sean exactamente iguales en todas las nubes. Esto significa que cuando hacemos un cambio, tiene que desplegarse automáticamente en ambas nubes sin que tengamos que hacer procesos diferentes.

También necesitamos que los despliegues sean rápidos, especialmente en la nube secundaria durante un failover. Si tarda mucho en desplegarse, el downtime aumenta y eso va contra nuestros objetivos. Además, necesitamos que todo sea reproducible, porque si algo falla, queremos poder recrearlo exactamente igual.

El problema es que cada proveedor de nube tiene sus propias herramientas de infraestructura como código (CloudFormation para AWS, ARM templates para Azure, etc.), y si usamos esas, creamos vendor lock-in. Necesitamos algo que funcione en todos lados.

## Decision

Decidimos usar **GitOps** que básicamente significa que Git es la fuente de verdad. Todo está en Git: el código, la configuración de infraestructura, y las configuraciones de las aplicaciones. Cuando hacemos un cambio, Git lo detecta y automáticamente lo despliega.

Para la infraestructura como código, usamos **Terraform** porque es cloud-agnostic. Podemos definir la misma infraestructura para Azure y AWS usando el mismo código, solo cambiamos el proveedor. Mantenemos configuraciones separadas de Terraform para cada nube, pero la lógica es la misma.

Para orquestar los despliegues de aplicaciones en Kubernetes, usamos **ArgoCD**. ArgoCD se conecta a nuestro repositorio de Git y cuando detecta cambios, automáticamente los despliega en los clusters de Kubernetes. Esto funciona tanto en Azure (AKS) como en AWS (EKS) porque ambos son Kubernetes.

Para los pipelines de CI/CD, usamos **GitHub Actions** o **GitLab CI** que construyen las imágenes de Docker y las suben a un registry (como Docker Hub o Azure Container Registry). Luego ArgoCD detecta que hay nuevas imágenes y las despliega.

Para empaquetar las aplicaciones, usamos **Helm Charts** que son como plantillas de Kubernetes. Esto nos permite tener la misma aplicación corriendo en ambas nubes con la misma configuración.

Para manejar secretos (como contraseñas, API keys, etc.), usamos **External Secrets Operator** que se conecta a servicios de secretos de cada nube (Azure Key Vault, AWS Secrets Manager) y los sincroniza con Kubernetes.

El flujo completo es: escribimos código → lo subimos a Git → el pipeline CI/CD construye las imágenes → las sube al registry → ArgoCD detecta los cambios → despliega en Kubernetes (primero en Azure, luego sincroniza con AWS).

## Consequences

- **Positivas:**
  - La infraestructura está completamente versionada en Git, así que podemos ver exactamente qué cambió y cuándo.
  - Si algo sale mal, podemos hacer rollback fácilmente porque todo está en Git.
  - El proceso de deployment es exactamente el mismo para todas las nubes, así que no hay sorpresas.
  - Los despliegues son automáticos y rápidos, no necesitamos intervención manual.
  - Todo está versionado, así que podemos volver a cualquier versión anterior si es necesario.

- **Negativas:**
  - Terraform y ArgoCD tienen una curva de aprendizaje, así que el equipo necesita capacitarse.
  - Tenemos que mantener configuraciones de Terraform separadas para cada nube, lo cual es trabajo adicional.
  - Manejar secretos en múltiples nubes es complicado y requiere configuración cuidadosa.
  - Necesitamos disciplina para seguir el workflow de GitOps, porque si alguien hace cambios manuales, se desincroniza.
  - Si ArgoCD falla, necesitamos sincronización manual, lo cual no es ideal.
