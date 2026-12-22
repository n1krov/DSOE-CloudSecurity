---
tipo: concepto
aliases: [OIDC, OpenID]
materia: [Seguridad en APIs]
estado: por-repasar
---
# OpenID Connect

Protocolo moderno de [[Autenticación]] construido sobre [[OAuth 2.0]] que utiliza [[JWT]] (`id_token`) para entregar información verificada sobre la identidad del usuario tras iniciar sesión, e incluye un protocolo de *discovery*. En las diapositivas del curso se lo denomina de forma abreviada «OpenID».

## Explicación
La Clase 5 de *Seguridad en APIs* (pp. 14–19) presenta dos flujos: **Authorization Code** (recomendado para aplicaciones web/móviles mediante código intermedio) y **Resource Owner Password Credentials (ROPC)** (desaconsejado actualmente en OAuth 2.1, aunque incluido como demo). También muestra un ejemplo real de `id_token` (estilo Auth0) y señala que evita crear registros independientes en sitios compatibles.

## Relaciones
- Construido sobre [[OAuth 2.0]]: añade la capa estándar de identidad (`id_token`) sobre el framework de autorización.
- Utiliza [[JWT]]: entrega los datos del usuario autenticado dentro de un `id_token` firmado.
- Habilita [[Single Sign-On (SSO)]] y [[Social Login]]: protocolo moderno para inicio de sesión federado en aplicaciones web y móviles.
- Alternativa moderna a [[SAML]]: basado en HTTP/REST y JSON/JWT en lugar de XML.

## Fuentes
- [[5.- Autenticación en APIs.pdf#page=14]]
- [[5.- Autenticación en APIs.pdf#page=15]]
- [[5.- Autenticación en APIs.pdf#page=16]]
- [[5.- Autenticación en APIs.pdf#page=17]]
- [[6.- Autorización.pdf#page=6]]

> [!question]- ¿Qué diferencia práctica existe entre OAuth 2.0 y OpenID Connect?
> [[OAuth 2.0]] gestiona **autorización** (permisos para acceder a recursos), mientras que OpenID Connect añade **autenticación** encima de OAuth entregando la identidad del usuario en un `id_token` en formato [[JWT]].
