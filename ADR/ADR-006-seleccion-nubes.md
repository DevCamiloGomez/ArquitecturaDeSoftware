# ADR 006 – Elegir nubes públicas primaria y secundaria

Date: 2024-01-XX  
Status: Accepted

## Context

El caso de estudio nos pide que usemos múltiples nubes públicas, pero no especifica cuáles. Tenemos que elegir una nube primaria donde correrá la aplicación normalmente y una secundaria donde haremos failover cuando falle la primaria.

Es importante que sean proveedores diferentes porque si ambas nubes están con el mismo proveedor (por ejemplo, ambas en Azure pero en diferentes regiones), si Azure tiene un problema global, ambas nubes se caen. Por eso necesitamos diferentes proveedores para reducir el riesgo. Ya sabemos lo que paso con AWS y Azure hace menos de un mes en periodos distintos.

Para la nube primaria, necesitamos algo que sea confiable, tenga buenos servicios, y cumpla con estándares empresariales. Para la secundaria, necesitamos servicios equivalentes para que la aplicación funcione igual, y que sea de un proveedor diferente.

Investigamos las tres grandes opciones: AWS (Amazon), Azure (Microsoft), y GCP (Google). Cada una tiene sus ventajas y desventajas.

## Decision

Después de analizar las opciones, decidimos usar **Microsoft Azure** como nube primaria y **Amazon Web Services (AWS)** como nube secundaria.

Azure nos parece la mejor opción para primaria porque tiene excelente integración con ecosistemas empresariales y es el que mas conocemos, tiene cumplimiento robusto con regulaciones (ISO, SOC, GDPR), y Azure Traffic Manager es muy bueno para manejar el failover de DNS.

Azure ofrece todos los servicios que necesitamos: Azure Kubernetes Service (AKS) para Kubernetes, Azure Functions y Container Apps para serverless, Azure SQL Database y Cosmos DB para bases de datos, Azure Blob Storage para archivos, y Azure Database Migration Service para replicación.

Para la secundaria, elegimos AWS porque es el proveedor más grande del mercado (así que tiene mucha documentación y comunidad), ofrece servicios equivalentes a Azure (EKS para Kubernetes, Lambda para serverless, RDS y DynamoDB para bases de datos, S3 para archivos), y Route 53 es excelente para DNS y failover.

Lo más importante es que son proveedores completamente diferentes, así que si Azure tiene un problema, AWS no se ve afectado y viceversa. Esto reduce significativamente el riesgo de que ambas nubes fallen al mismo tiempo.

## Consequences

- **Positivas:**
  - Azure tiene excelente integración con herramientas empresariales de Microsoft que muchas empresas ya usan.
  - Ambos proveedores cumplen con regulaciones importantes (ISO, SOC, GDPR), así que no hay problemas de compliance.
  - Los servicios están maduros y bien documentados, así que podemos encontrar soluciones cuando tenemos problemas.
  - Tanto Azure como AWS tienen buen soporte para Kubernetes (AKS y EKS), así que nuestra estrategia de abstracción funciona bien.
  - Azure Traffic Manager y AWS Route 53 son herramientas robustas para manejar el failover de DNS.

- **Negativas:**
  - Necesitamos aprender y mantener expertise en dos proveedores diferentes (Azure y AWS), lo cual requiere más capacitación.
  - Puede haber pequeñas diferencias en cómo funcionan los servicios equivalentes, así que necesitamos abstracción para manejarlas.
  - Transferir datos entre Azure y AWS cuesta dinero, así que hay costos adicionales de transferencia.
  - Tenemos que gestionar credenciales y permisos para dos proveedores, lo cual es más complejo que con uno solo.
  - Necesitamos hacer pruebas adicionales para asegurarnos de que los servicios equivalentes funcionan igual en ambos lados.

