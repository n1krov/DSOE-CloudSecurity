---
tipo: concepto
aliases: [AuthN]
materia: [Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# Autenticación

Proceso de identificar y verificar quién es el usuario, cliente o servicio consumidor que solicita acceder a un sistema. Se basa en factores como algo que se **conoce** (contraseña), algo que se **es** (biometría) o algo que se **tiene** (token).

## Explicación
La Clase 5 de *Seguridad en APIs* señala que combinar dos factores conforma MFA (*Multi-Factor Authentication*) y que la tendencia apunta hacia esquemas *passwordless*. Dado que HTTP es *stateless*, la autenticación se mantiene entre peticiones mediante cookies (`httpOnly` en web) o tokens (`Authorization: Bearer access_token`). El curso distingue escenarios **B2C** (aplicaciones web/móviles para usuarios finales), **B2B** (servicios consumidores) y la delegación hacia un [[Proveedor de Identidad (IdP)]] externo.

## Relaciones
- Antecede a [[Autorización]]: primero se verifica la identidad y luego se comprueban permisos.
- Se delega en [[Proveedor de Identidad (IdP)]]: evita construir y asegurar un servidor de login propio.
- Se simplifica con [[Single Sign-On (SSO)]], [[SAML]], [[OpenID Connect]] y [[Social Login]]: protocolos y experiencias centralizadas de inicio de sesión.
- Usa [[JWT]] y cookies: mecanismos para transportar el estado autenticado.
- Cuando falla en una API devuelve `401 Unauthorized` ([[Códigos de estado HTTP]]).
- Componente clave de [[IAM (Gestión de Identidad y Acceso)]]: ED5 (pp. 18–19) repasa los tres factores de autenticación e ilustra el acceso multifactor (MFA) hacia nube, red y proveedores externos.

## Fuentes
- [[4.- Json Web Tokens.pdf#page=4]]
- [[5.- Autenticación en APIs.pdf#page=3]]
- [[5.- Autenticación en APIs.pdf#page=4]]
- [[5.- Autenticación en APIs.pdf#page=5]]
- [[5.- Autenticación en APIs.pdf#page=6]]
- [[5.- Autenticación en APIs.pdf#page=7]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=18]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=19]]

> [!question]- ¿Qué tres categorías de factores de autenticación enumera la Clase 5?
> Algo que se conoce (por ejemplo, una contraseña), algo que se es (biometría) y algo que se tiene (un token físico o digital).
