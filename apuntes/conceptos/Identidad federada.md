---
tipo: concepto
aliases: [Federated identity]
materia: [Seguridad en APIs]
estado: por-repasar
---
# Identidad federada

Esquema de gestión de identidades habilitado por un [[Proveedor de Identidad (IdP)]] en el que una única identidad de usuario se reutiliza para autenticarse en múltiples aplicaciones y servicios, incluso extendiendo identidades *on-premise* hacia la nube.

## Explicación
La Clase 5 de *Seguridad en APIs* (p. 8) la presenta como una de las principales capacidades que aporta un IdP junto con el registro centralizado de eventos de login y el [[Single Sign-On (SSO)]], evitando duplicar cuentas y contraseñas en cada aplicación.

## Relaciones
- Habilitada por [[Proveedor de Identidad (IdP)]]: el IdP verifica la identidad una sola vez y emite pruebas de autenticación hacia las aplicaciones conectadas.
- Asociada a [[Single Sign-On (SSO)]]: ofrece al usuario una experiencia de inicio de sesión unificada.
- Se implementa mediante [[SAML]] y [[OpenID Connect]]: protocolos estándar para intercambiar atributos de identidad.

## Fuentes
- [[5.- Autenticación en APIs.pdf#page=8]]

> [!question]- ¿Qué ventaja aporta la identidad federada frente a mantener usuarios locales en cada aplicación?
> Permite reutilizar una única identidad confiable gestionada por el IdP en múltiples aplicaciones (locales o en la nube), centralizando la seguridad y el registro de accesos.
