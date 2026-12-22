---
tipo: concepto
aliases: [Social logins]
materia: [Seguridad en APIs]
estado: por-repasar
---
# Social Login

Implementación práctica del protocolo [[OpenID Connect]] que permite a un usuario autenticarse en una aplicación o [[Proveedor de Identidad (IdP)]] aprovechando la identidad que ya posee en una red social (como Facebook o Google), sin completar un registro manual propio.

## Explicación
La Clase 5 de *Seguridad en APIs* (p. 20) lo ilustra con un *mockup* de pantalla de inicio de sesión que ofrece botones de redes sociales junto al formulario clásico de usuario y contraseña. *(Nota: la captura original incluye el botón obsoleto «Login with Google+», servicio discontinuado en 2019.)*

## Relaciones
- Implementa [[OpenID Connect]]: utiliza sus flujos y tokens para recibir la identidad validada desde el proveedor social.
- Puede integrarse con [[Proveedor de Identidad (IdP)]]: permite unificar logins sociales y corporativos en una sola puerta de entrada.

## Fuentes
- [[5.- Autenticación en APIs.pdf#page=20]]

> [!question]- ¿Qué protocolo subyacente utiliza habitualmente el Social Login según la Clase 5?
> [[OpenID Connect]], construido sobre [[OAuth 2.0]].
