# Architectural Decision Records (ADR)

Este directorio contiene los Architectural Decision Records para el caso de **Multi-cloud Failover que es el que nos ha puesto el Ingeniero Boris como proyecto del semestre**.

## Integrantes del proyecto

Camilo Alonso Gomez Castellanos - 1151967
Walter Steven Casadiegos Quintero - 1152189
Jhony Gabriel Quintero Gomez - 1151958
Andres Eduardo Garcia Sosa - 1151861

## Contexto del Proyecto

Este conjunto de ADRs documenta las decisiones arquitectónicas clave para implementar una solución multi-nube que permite:
- Failover automático y manual entre nubes públicas
- Sincronización de datos segura
- Arquitectura cloud-agnostic sin vendor lock-in
- Mínimo downtime durante transiciones

## Template Utilizado

Se utiliza el template de **Nygard** (original) con la siguiente estructura:
- **Status**: Estado actual de la decisión
- **Context**: Antecedentes y fuerzas que influyen
- **Decision**: Opción elegida y razonamiento
- **Consequences**: Impactos positivos y negativos

## Convenciones

- Los ADRs se numeran secuencialmente (ADR-001, ADR-002, etc.)
- El nombre del archivo incluye el número y un título descriptivo
- Todos los ADRs están en formato Markdown como vimos en clase (.md)
- El status puede ser: Proposed, Accepted, Deprecated, Superseded

## Referencias

- [ADR Template de Nygard] la usamos para todos los ADR por la facilidad que tenia para ser entendida
- Caso de estudio: Multi-cloud Failover 
- Presentación ADR vistas en clase

