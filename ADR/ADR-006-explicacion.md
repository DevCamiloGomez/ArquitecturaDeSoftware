# Explicación Detallada: ADR 006 – Selección de Nubes Públicas Primaria y Secundaria

## Propósito de esta Explicación

Este documento proporciona una explicación detallada del ADR-006 para facilitar la defensa durante la socialización. Explica por qué elegimos Azure como primaria y AWS como secundaria, y cómo esta selección apoya nuestra estrategia multi-nube.

## ¿Por qué esta Decisión es Crítica?

El caso de estudio requiere múltiples nubes públicas, pero no especifica cuáles. Esta decisión establece las bases para todo el resto de la arquitectura. Si elegimos mal, puede afectar todas las demás decisiones.

## Contexto Detallado

### Por qué Diferentes Proveedores

**¿Qué es un proveedor de nube?** Es una empresa que ofrece servicios de computación en la nube (servidores virtuales, almacenamiento, bases de datos, etc.) a través de internet. En lugar de comprar servidores físicos, "alquilas" recursos de computación según lo necesites. Los principales son AWS (Amazon Web Services), Azure (Microsoft Azure), y GCP (Google Cloud Platform).

Es crítico que sean **proveedores diferentes**. Si ambas nubes están con el mismo proveedor (por ejemplo, Azure en región Este de EE.UU. y Azure en región Oeste de EE.UU.), si Azure tiene un problema global, ambas nubes se caen.

**Ejemplo real**: En 2020, AWS tuvo un problema en una región que afectó múltiples servicios. Si hubiéramos tenido ambas nubes en AWS (aunque en diferentes regiones), ambas se habrían visto afectadas.

Al usar Azure como primaria y AWS como secundaria, si Azure tiene un problema global, AWS no se ve afectado y viceversa. Esto reduce significativamente el riesgo.

### Azure como Primaria - Razones

**1. Integración Empresarial**
- Muchas empresas ya usan Microsoft Office 365, Active Directory, etc.
- Azure se integra naturalmente con estos servicios
- Facilita la adopción porque el equipo ya está familiarizado con el ecosistema de Microsoft

**2. Cumplimiento Regulatorio**
- Azure tiene certificaciones robustas: **ISO 27001** (estándar internacional de seguridad de la información), **SOC 2** (estándar de seguridad y disponibilidad), **GDPR compliance** (cumplimiento con el Reglamento General de Protección de Datos de la UE)
- Cumple con regulaciones de diferentes países
- Importante para empresas que manejan datos sensibles

**3. Azure Traffic Manager**
- Excelente herramienta para manejar **DNS** (Sistema de Nombres de Dominio - convierte nombres como www.miapp.com en direcciones IP) y failover
- Fácil de configurar y mantener
- Integrado nativamente con Azure

**4. Servicios Maduros**
- Azure tiene servicios bien establecidos (llevan tiempo en el mercado y están probados) y documentados
- Buena comunidad (muchos desarrolladores que pueden ayudar) y soporte técnico
- Estabilidad y confiabilidad probadas (han demostrado que funcionan bien en producción)

### AWS como Secundaria - Razones

**1. Mayor Cuota de Mercado**
- AWS es el proveedor más grande del mercado (tiene el mayor porcentaje de clientes)
- Más documentación (guías, tutoriales, ejemplos) y recursos disponibles
- Comunidad más grande (más desarrolladores que usan AWS), más fácil encontrar soluciones a problemas

**2. Servicios Equivalentes**
- EKS (equivalente a AKS)
- Lambda (equivalente a Azure Functions)
- RDS (equivalente a Azure SQL Database)
- S3 (equivalente a Azure Blob Storage)
- Route 53 (equivalente a Azure Traffic Manager)

**3. Diferente Proveedor**
- Reduce riesgo de fallos compartidos
- Si Azure falla, AWS no se ve afectado

**4. Costos Competitivos**
- Modelos de **pricing** (precios) flexibles (puedes pagar por uso, por reserva, etc.)
- Puede ser más económico en algunos casos
- Buen valor por el dinero (relación costo-beneficio)

## Preguntas Comunes y Respuestas

### ¿Por qué no AWS como primaria?

AWS es excelente, pero Azure tiene mejor integración con ecosistemas empresariales de Microsoft. Muchas empresas ya usan Microsoft, así que Azure es más natural para ellas. Además, Azure Traffic Manager es muy bueno para nuestro caso de uso.

### ¿Por qué no GCP (Google Cloud Platform)?

GCP es bueno, pero tiene menor adopción empresarial comparado con AWS y Azure. También tiene un ecosistema más pequeño, menos documentación, y menos recursos disponibles. Para un proyecto académico, es mejor usar los proveedores más establecidos y documentados.

### ¿No es mejor usar la misma nube en diferentes regiones?

No, porque si el proveedor tiene un problema global, todas las regiones se ven afectadas. Necesitamos diferentes proveedores para reducir el riesgo de fallos compartidos.

### ¿Qué pasa si Azure es más caro que AWS?

Sí, Azure puede ser más caro en algunos servicios, pero elegimos Azure como primaria por otras razones (integración empresarial, cumplimiento, etc.). AWS como secundaria nos da flexibilidad de costos. Además, el costo de un fallo sería mucho mayor que la diferencia de precios.

### ¿Cómo garantizamos que los servicios sean equivalentes?

Hacemos pruebas exhaustivas para validar que los servicios equivalentes (AKS vs EKS, Azure SQL vs RDS, etc.) funcionan igual. También usamos abstracción (Kubernetes, bases de datos estándar) para minimizar las diferencias.

### ¿Qué pasa si cambian los requisitos y necesitamos otra nube?

Como usamos abstracción cloud-agnostic (Kubernetes, bases de datos estándar, Terraform), podemos agregar otra nube relativamente fácil. Solo necesitamos crear nuevas configuraciones de Terraform y desplegar en la nueva nube.

## Cómo Defender esta Decisión

### Puntos Clave a Mencionar:

1. **Diferentes proveedores reducen riesgo**: Si Azure falla, AWS no se ve afectado y viceversa.

2. **Azure tiene mejor integración empresarial**: Facilita adopción y cumplimiento regulatorio.

3. **AWS tiene mayor ecosistema**: Más documentación, más recursos, más comunidad.

4. **Servicios equivalentes**: Ambos proveedores ofrecen servicios equivalentes que funcionan con nuestra estrategia de abstracción.

5. **Flexibilidad de costos**: Podemos optimizar costos usando ambos proveedores.

### Posibles Objeciones y Cómo Responderlas:

**"Azure es más caro"**
- Puede ser cierto en algunos servicios, pero elegimos Azure por otras razones (integración, cumplimiento). Además, el costo de un fallo sería mucho mayor que la diferencia de precios.

**"AWS tiene más servicios"**
- Es cierto, pero no necesitamos todos los servicios. Solo necesitamos los equivalentes a Azure, y ambos proveedores los tienen.

**"¿Por qué no usar la misma nube en diferentes regiones?"**
- Porque si el proveedor tiene un problema global, todas las regiones se ven afectadas. Necesitamos diferentes proveedores para reducir el riesgo.

**"GCP es más innovador"**
- Puede ser, pero para un proyecto académico, es mejor usar proveedores más establecidos (que llevan más tiempo y están probados) y documentados. AWS y Azure tienen más recursos (tutoriales, ejemplos, documentación) y ejemplos disponibles.

**"Necesitar expertise en dos proveedores es más trabajo"**
- Es cierto, pero es necesario para cumplir con el requisito de múltiples nubes. Además, Kubernetes y las abstracciones que usamos reducen la necesidad de expertise profundo en cada proveedor.

## Conclusión

Esta decisión establece las bases para toda la arquitectura. Azure como primaria ofrece mejor integración empresarial y cumplimiento, mientras que AWS como secundaria ofrece mayor ecosistema y flexibilidad. Lo más importante es que son proveedores diferentes, lo que reduce significativamente el riesgo de fallos compartidos. Esta selección apoya nuestra estrategia de abstracción cloud-agnostic y permite que el sistema funcione igual en ambas nubes.
