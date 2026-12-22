---
tipo: apunte
materia: Seguridad en APIs
fuente: "[[4.- Json Web Tokens.pdf]]"
---
# ED4 — Clase 4: JSON Web Tokens (JWT)

Docente: **Arsenio Aguirre** — *DevSecOps Cloud Security* ([[4.- Json Web Tokens.pdf#page=1|diapositiva 1]]).

## Ideas principales

- [[JWT]] (*JSON Web Token*) es un estándar abierto definido por el IETF en el **RFC 7519** para intercambiar información de forma compacta, simple y segura entre partes.
- Se usa principalmente en tres escenarios: **[[Autenticación]]**, **[[Autorización]]** y **manejo de sesiones del lado del cliente**.
- Un JWT firmado consta de tres partes JSON/binarias separadas por puntos y codificadas: **cabecera (*header*)**, **datos (*payload* con *claims*)** y **firma (*signature*)**.
- La **firma** (con [[HMAC]] o [[RSASSA]]) aporta **integridad** (impide alterar datos sin detección); la **confidencialidad** requiere **cifrado**. Usar `"alg": "none"` produce un token **no seguro** sin firma.

## Desarrollo

### 1. Temario de la clase

La diapositiva 2 lista: ¿Qué es JWT?, ¿Dónde se usa JWT?, Formato, Casos prácticos y Consideraciones de seguridad ([[4.- Json Web Tokens.pdf#page=2|diapositiva 2]]).

### 2. ¿Qué es JWT?

Según la diapositiva 3 ([[4.- Json Web Tokens.pdf#page=3|diapositiva 3]]):

- Estándar abierto definido por el **IETF** en el **RFC 7519**.
- Define un formato para la transferencia de información.
- Garantiza la **integridad** mediante el uso de algoritmos de **firmas**.
- Garantiza la **confidencialidad** mediante el uso de algoritmos de **cifrado** de información.
- Puntos clave de su arquitectura: **seguridad, compacto y simple de usar**.
- Estándar para el intercambio de información de manera segura entre partes.

> [!note] Agregado por el agente
> Conviene distinguir **JWS** (JSON Web Signature, el JWT firmado habitual cuyo *payload* es legible porque solo está codificado en Base64URL) de **JWE** (JSON Web Encryption, que sí cifra el contenido para aportar confidencialidad). Un JWT «común» firmado **no** oculta sus datos.

### 3. ¿Dónde se usa JWT?

![[ed4-c4-p04-donde-se-usa-jwt.png]]
Los tres casos de uso de [[JWT]]: (1) **[[Autenticación]]** de usuarios y servicios; (2) **[[Autorización]]** de usuarios y servicios; (3) **manejo de sesiones del lado del cliente** (donde HTTP es *stateless* y las *cookies* permiten mantener estado). Las firmas protegen contra la alteración de los datos por parte del cliente, mientras que el cifrado evita que terceras partes puedan leerlos. *(Nota: en la esquina superior derecha del original, la etiqueta «Usuarios» aparece repetida/suelta debajo del ícono de checklist.)* Fuente: [[4.- Json Web Tokens.pdf#page=4]] (diapositiva 4).

### 4. Formato JWT: seguro vs. no seguro

![[ed4-c4-p05-formato-jwt-seguro.png]]
Estructura de un [[JWT]] **seguro** (firmado), compuesto por tres segmentos separados por `.` y codificados:
- **Cabecera (JSON)**: indica el algoritmo (`"alg": "HS256"` o `"RS256"`) y el tipo (`"typ": "JWT"`).
- **Datos (JSON)**: contiene *claims* o reclamaciones (estándar de la especificación o definidas por el usuario), como `iss`, `sub`, `name`, `aud`, `admin` y `scope`.
- **Firma**: aporta integridad al token. Puede calcularse con [[HMAC]] simétrico (`secret`, `sha256` — marcado con ícono de advertencia ⚠️ por requerir secreto compartido) o con [[RSASSA]] asimétrico (`privateKey`, `sha256` — marcado con llave verificada). Fuente: [[4.- Json Web Tokens.pdf#page=5]] (diapositiva 5).

![[ed4-c4-p06-formato-jwt-no-seguro.png]]
Estructura de un [[JWT]] **no seguro**: solo tiene dos partes (cabecera y datos), **sin firma**, porque en la cabecera se especifica `"alg": "none"`. Cualquiera podría modificar los *claims* (por ejemplo, `sub`, `session`, `lastpage`) sin que el servidor pueda detectar la alteración. Fuente: [[4.- Json Web Tokens.pdf#page=6]] (diapositiva 6).

> [!note] Agregado por el agente
> Observaciones técnicas sobre las diapositivas 5 y 6:
> 1. **Codificación**: los slides dicen *Base64*, pero el RFC 7519 exige **Base64URL** (variante segura para URLs, sin `+`, `/` ni padding `=`).
> 2. **Token de ejemplo en la parte superior**: la cadena `eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXV...` está truncada (longitud inválida de 33 caracteres en la cabecera, decodifica `{"alg":"RS256","typ":"JW`) y proviene de un token distinto de Auth0 (`iss: https://dev-u3ch2zt7.auth0.com/`, `sub: isMakjtWwTz0o7eMduON9Hhp8w6ezcHu@clients`), por lo que no coincide con los JSON dibujados en los recuadros (ni siquiera en la diapositiva 6, donde la caja dice `"alg": "none"`).
> 3. **Fórmulas de firma en la diapositiva 5**: ambas expresiones tienen un paréntesis de cierre extra al final (`hmac(...,secret, sha256))` y `rsassa(...,privateKey, sha256))`), y `"scope"` usa comillas tipográficas curvas (`“ ”`) en lugar de comillas rectas válidas en JSON (`" "`).

### 5. HMAC y RSASSA (diapositivas vacías)

En el PDF de la Clase 4, las diapositivas 7 (**«HMAC»**, [[4.- Json Web Tokens.pdf#page=7|p. 7]]) y 8 (**«RSASSA»**, [[4.- Json Web Tokens.pdf#page=8|p. 8]]) contienen **únicamente el título**, sin texto ni diagramas. Probablemente el docente las explicó de forma oral o con pizarra durante la clase en vivo.

> [!note] Agregado por el agente
> En el contexto de [[JWT]] (diapositiva 5):
> - **[[HMAC]]** (*Hash-based Message Authentication Code*, ej. `HS256`): algoritmo **simétrico** que usa una **misma clave secreta (`secret`)** tanto para firmar como para verificar. Si el emisor y varios consumidores comparten el secreto, cualquiera de ellos podría falsificar tokens (de ahí el ícono de advertencia ⚠️ en la diapositiva 5).
> - **[[RSASSA]]** (*RSA Signature Scheme with Appendix*, ej. `RS256`): algoritmo **asimétrico** que firma con la **clave privada (`privateKey`)** del emisor y permite que cualquier servicio verifique la firma con la **clave pública**, sin poder emitir tokens falsos.

### 6. Demo mencionada

La diapositiva 9 anuncia una **«Demo generación de Json Web Tokens»** ([[4.- Json Web Tokens.pdf#page=9|diapositiva 9]]). No incluye capturas ni enlaces en el PDF.

## Preguntas de repaso

> [!question]- ¿Qué RFC define JWT y qué dos propiedades de seguridad se logran con firma y cifrado?
> El **RFC 7519** (IETF). La **firma** garantiza **integridad** (detecta alteraciones) y el **cifrado** garantiza **confidencialidad** (evita que terceros lean los datos) ([[4.- Json Web Tokens.pdf#page=3|diapositivas 3–4]]).

> [!question]- ¿Cuáles son las tres partes de un JWT firmado y qué contiene cada una?
> Cabecera JSON (*header*, con `alg` y `typ`), datos JSON (*payload*, con *claims* o reclamaciones estándar o definidas por el usuario) y firma (*signature*, generada sobre cabecera y datos codificados) ([[4.- Json Web Tokens.pdf#page=5|diapositiva 5]]).

> [!question]- ¿Por qué un JWT con `"alg": "none"` se considera no seguro?
> Porque omite la firma (solo incluye cabecera y datos), impidiendo que el servidor verifique si el contenido fue manipulado por el cliente o un tercero ([[4.- Json Web Tokens.pdf#page=6|diapositiva 6]]).

> [!question]- ¿Qué diferencia hay en el esquema de la diapositiva 5 entre firmar con HMAC (`HS256`) y firmar con RSASSA (`RS256`)?
> [[HMAC]] usa una clave secreta compartida (`secret`), lo que implica mayor riesgo si se filtra o se reparte entre servicios (marcado con alerta ⚠️ en el slide); [[RSASSA]] usa una `privateKey` solo en el emisor para firmar ([[4.- Json Web Tokens.pdf#page=5|diapositiva 5]]).
