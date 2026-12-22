---
tipo: concepto
aliases: [JSON Web Token, JSON Web Tokens, RFC 7519]
materia: [Seguridad en APIs]
estado: por-repasar
---
# JWT

Sigla de *JSON Web Token*: estándar abierto definido por el IETF en el RFC 7519 que establece un formato compacto, simple y seguro para transmitir información en JSON entre dos partes. Un JWT firmado consta de tres segmentos separados por puntos: cabecera (*header*), carga útil con *claims* (*payload*) y firma (*signature*).

## Explicación
Se utiliza principalmente en [[Autenticación]], [[Autorización]] y manejo de sesiones del lado del cliente (debido a que HTTP es *stateless*). La firma garantiza **integridad** (que no haya sido alterado), no confidencialidad por defecto (el *header* y el *payload* van codificados en Base64URL —el slide escribe `Base64`— y son legibles). Un JWT con `"alg": "none"` omite la firma y resulta **no seguro**. Los algoritmos de firma mostrados en Clase 4 son [[HMAC]] (`HS256`) y [[RSASSA]] (`RS256`).

## Relaciones
- Se firma simétricamente con [[HMAC]]: usa un secreto compartido (`HS256`).
- Se firma asimétricamente con [[RSASSA]]: usa clave privada para firmar y pública para verificar (`RS256`).
- Transporta [[Audiencias y Scopes en JWT]]: incluye claims como `aud`, `scope` y custom claims de [[Control de acceso basado en roles (RBAC)|RBAC]] (`role`, `permission`).
- Formato usado por [[OpenID Connect]]: el `id_token` emitido tras autenticar al usuario es un JWT.
- Soporta [[Autenticación]] y [[Autorización]]: viaja habitualmente en la cabecera `Authorization: Bearer <token>`.

## Fuentes
- [[4.- Json Web Tokens.pdf#page=3]]
- [[4.- Json Web Tokens.pdf#page=4]]
- [[4.- Json Web Tokens.pdf#page=5]]
- [[4.- Json Web Tokens.pdf#page=6]]
- [[5.- Autenticación en APIs.pdf#page=17]]
- [[6.- Autorización.pdf#page=7]]
- [[6.- Autorización.pdf#page=8]]
- [[6.- Autorización.pdf#page=12]]

> [!question]- ¿Un JWT firmado oculta el contenido del payload para que nadie pueda leerlo?
> No. La firma solo protege la **integridad** (detecta alteraciones); el *header* y el *payload* están codificados (no cifrados), por lo que no debe incluirse información secreta sensible en texto plano.
