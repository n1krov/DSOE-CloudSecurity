---
tipo: concepto
aliases: [Security Assertion Markup Language, SAML 2.0]
materia: [Seguridad en APIs]
estado: por-repasar
---
# SAML

Sigla de *Security Assertion Markup Language*: estándar abierto liberado en 2005 y basado en XML para el intercambio seguro de datos de [[Autenticación]] y atributos de usuario entre dominios. Soporta firma digital y cifrado de mensajes.

## Explicación
La Clase 5 de *Seguridad en APIs* (pp. 10–13) describe tres actores principales —**Principal** (usuario), **Proveedor de servicios (SP)** y **[[Proveedor de Identidad (IdP)]]**— que interactúan mediante redirecciones del navegador usando `SAML Request` (`<saml2p:AuthnRequest>`) y `SAML Response` (aserción XML firmada con certificado X.509 y `AttributeStatement`).

## Relaciones
- Protocolo de [[Single Sign-On (SSO)]] e [[Identidad federada]]: muy usado en entornos corporativos y SaaS.
- Depende de un [[Proveedor de Identidad (IdP)]]: el IdP autentica al usuario y firma la aserción XML.
- Alternativa tradicional a [[OpenID Connect]]: XML y aserciones frente a JSON/JWT sobre HTTP REST.

## Fuentes
- [[5.- Autenticación en APIs.pdf#page=10]]
- [[5.- Autenticación en APIs.pdf#page=11]]
- [[5.- Autenticación en APIs.pdf#page=12]]
- [[5.- Autenticación en APIs.pdf#page=13]]

> [!question]- ¿Qué tres roles participan en un flujo de autenticación SAML?
> El usuario (*Principal*), el Proveedor de servicios (*Service Provider* o aplicación a la que quiere acceder) y el [[Proveedor de Identidad (IdP)]].
