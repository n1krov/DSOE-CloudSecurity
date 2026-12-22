---
tipo: concepto
aliases: [IdP, IDP, Identity Provider, Proveedor de identidad]
materia: [Seguridad en APIs]
estado: por-repasar
---
# Proveedor de Identidad (IdP)

Servicio especializado que verifica y valida la identidad de los usuarios, almacena sus datos de identidad y mantiene un registro centralizado de eventos de inicio de sesión. Permite delegar la complejidad y el riesgo de operar un servidor de autenticación propio.

## Explicación
Un IdP habilita experiencias de [[Single Sign-On (SSO)]] e [[Identidad federada]], además de extender la autenticación hacia la nube cuando el directorio de identidades reside *on-premise*. En los diagramas de las Clases 5 y 6, el IdP externo se ubica delante del `API Gateway BFF` y emite aserciones o tokens usando protocolos como [[SAML]] y [[OpenID Connect]], pudiendo integrarse también con [[Social Login]].

## Relaciones
- Habilita [[Single Sign-On (SSO)]] e [[Identidad federada]]: centraliza credenciales y acceso a múltiples aplicaciones.
- Actúa como emisor en [[SAML]]: firma y entrega el `SAML Response`.
- Descarga responsabilidades de [[Autenticación]] y [[API Gateway]]: permite delegar el servidor de autorización en un servicio especializado.
- Puede integrarse con [[Social Login]]: incorpora redes sociales como orígenes de identidad.

## Fuentes
- [[1.- Introducción a la seguridad en APIs.pdf#page=8]]
- [[5.- Autenticación en APIs.pdf#page=7]]
- [[5.- Autenticación en APIs.pdf#page=8]]
- [[5.- Autenticación en APIs.pdf#page=10]]

> [!question]- ¿Qué beneficio operativo aporta delegar la autenticación en un Proveedor de Identidad (IdP)?
> Centraliza el login, la auditoría de accesos y el SSO, y evita asumir la carga de seguridad de mantener un servidor de autorización propio en cada aplicación.
