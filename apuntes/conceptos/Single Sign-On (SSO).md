---
tipo: concepto
aliases: [SSO, Single Sign On]
materia: [Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# Single Sign-On (SSO)

Mecanismo de [[Autenticación]] que centraliza las pantallas de inicio de sesión de múltiples aplicaciones en una única puerta de acceso, permitiendo que el usuario ingrese sus credenciales una sola vez para acceder a todos los servicios habilitados.

## Explicación
Muy difundido en aplicaciones SaaS con credenciales corporativas, SSO reduce la proliferación de contraseñas y permite propagar atributos adicionales del usuario hacia las aplicaciones mediante protocolos estándar como [[SAML]] (basado en XML) y [[OpenID Connect]] (basado en OAuth 2.0 y JWT).

## Relaciones
- Ofrecido por [[Proveedor de Identidad (IdP)]]: centraliza la verificación de credenciales y la sesión única.
- Relacionado con [[Identidad federada]]: aprovecha una única identidad compartida entre distintas aplicaciones.
- Implementado mediante [[SAML]] y [[OpenID Connect]]: los dos protocolos principales desarrollados en la Clase 5.
- Beneficio destacado de [[IAM (Gestión de Identidad y Acceso)]]: ED5 (p. 21) resalta que SSO mejora la experiencia de usuario al evitar introducir contraseñas en cada sistema.

## Fuentes
- [[5.- Autenticación en APIs.pdf#page=8]]
- [[5.- Autenticación en APIs.pdf#page=9]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=21]]

> [!question]- ¿Qué problema de experiencia y seguridad resuelve Single Sign-On (SSO)?
> Evita que el usuario gestione y repita credenciales distintas en cada aplicación, concentrando el inicio de sesión y el control de accesos en un único punto.
