# ADR 007 – Elegir estrategia de gestión de identidad y autenticación multi-nube

Date: 2024-01-XX  
Status: Accepted

## Context

Este es un tema importante que el caso de estudio menciona pero no entra mucho en detalle. El problema es que necesitamos que los usuarios puedan autenticarse (iniciar sesión) sin importar qué nube esté activa. Si usamos Azure AD cuando Azure es la primaria, ¿qué pasa cuando hacemos failover a AWS? Los usuarios no podrían autenticarse porque Azure AD estaría en la nube que falló.

Además, el caso de estudio dice que la autenticación debe ser genérica y no depender de servicios específicos de ninguna nube. Esto significa que no podemos usar Azure AD ni AWS Cognito directamente, porque crearíamos vendor lock-in.

También necesitamos que las sesiones persistan durante el failover. Si un usuario está logueado y hacemos failover, no queremos que tenga que volver a iniciar sesión. Eso sería una mala experiencia de usuario.

El sistema necesita soportar diferentes métodos de autenticación (OAuth, SAML, LDAP) porque diferentes empresas pueden tener diferentes sistemas de identidad. Y tiene que funcionar tanto para el portal web como para las aplicaciones móviles (iOS y Android).

## Decision

Después de investigar, decidimos implementar un servicio de identidad y autenticación completamente independiente de los proveedores de nube. Usamos **Auth0 o Keycloak** como nuestro Identity Provider (IdP) central.

Auth0 es un servicio gestionado (pagamos y ellos se encargan de todo), mientras que Keycloak es open source y lo podemos hostear nosotros mismos. Para este proyecto, probablemente usemos Auth0 porque es más fácil de configurar, aunque Keycloak es más flexible y no tiene costos de licencia.

Usamos **OAuth 2.0 y OpenID Connect** como protocolos estándar. Estos son protocolos ampliamente usados y soportados, así que funcionan con casi cualquier sistema. Para las sesiones, usamos **tokens JWT** que son stateless, lo que significa que no necesitamos guardar información de sesión en el servidor. Esto es perfecto para failover porque el token tiene toda la información necesaria.

Configuramos el IdP para que corra en ambas nubes (Azure y AWS) para alta disponibilidad. Si una nube falla, el IdP sigue funcionando en la otra. La configuración de usuarios se replica entre ambas nubes para que sea consistente.

Para validar los tokens, usamos un **API Gateway** (como Kong o Traefik) que valida los tokens JWT sin importar dónde esté corriendo. Esto significa que la validación funciona igual en Azure y AWS.

El flujo funciona así: el usuario se autentica con Auth0/Keycloak, recibe un token JWT, y ese token se usa para todas las peticiones. El API Gateway valida el token y permite o deniega el acceso. Si hacemos failover, el token sigue siendo válido porque el API Gateway en la nueva nube también puede validarlo.

## Consequences

- **Positivas:**
  - Completamente independiente de proveedores cloud, así que no hay vendor lock-in.
  - Las sesiones son stateless (los tokens JWT), así que el failover es transparente para los usuarios.
  - OAuth y OpenID Connect son estándares de la industria, así que hay mucha documentación y soporte.
  - Soporta múltiples métodos de autenticación (OAuth, SAML, LDAP), así que es flexible.
  - Es escalable y seguro porque los tokens JWT son estándar y probados.

- **Negativas:**
  - Tenemos que gestionar y mantener un IdP adicional (Auth0 o Keycloak), lo cual es trabajo extra.
  - Auth0 cuesta dinero (es un servicio pago), y Keycloak requiere infraestructura propia.
  - Necesitamos sincronizar la configuración de usuarios entre ambas nubes, lo cual puede ser complicado.
  - Agrega complejidad a la arquitectura porque ahora tenemos otro componente más que mantener.
  - Requiere que el equipo entienda OAuth/OIDC y cómo manejar tokens, lo cual tiene una curva de aprendizaje.

