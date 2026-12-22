---
tipo: apunte
materia: Seguridad en APIs
fuente: "[[6.- Autorización.pdf]]"
---
# ED4 — Clase 6: Autorización

Docente: **Arsenio Aguirre** — *DevSecOps Cloud Security* ([[6.- Autorización.pdf#page=1|diapositiva 1]]).

## Ideas principales

- La [[Autorización]] valida en el *backend* (servidor) si un usuario o proceso tiene permiso para acceder a un recurso (control de acceso), aplicando el **principio del menor privilegio**; el modelo más usado es [[Control de acceso basado en roles (RBAC)|RBAC]].
- [[OAuth 2.0]] es un estándar abierto de **autorización delegada** que permite a una aplicación actuar en nombre del usuario sin compartir sus credenciales; a diferencia de [[OpenID Connect]], **no define el formato de los tokens** (no obliga a usar [[JWT]]).
- En un [[JWT]], la **audiencia (`aud`)** especifica a qué recurso del servidor está destinado el token y los ***scopes* (`scope` / `scp`)** definen los permisos habilitados; ambos —junto con roles o permisos en *claims* personalizados— deben validarse siempre del lado del servidor.

## Desarrollo

### 1. ¿Qué es Autorización?

Según la diapositiva 3 ([[6.- Autorización.pdf#page=3|diapositiva 3]]):

- Proceso de validar si los usuarios o procesos que quieren acceder a los servicios están autorizados o no (**control de acceso**).
- Existen distintos modelos de control de acceso: **DAC**, **[[Control de acceso basado en roles (RBAC)|RBAC]]**, **ABAC**, entre otros.
- El más usado actualmente es **RBAC** (*Role Based Access Control*).
- La autorización es un proceso realizado a nivel del ***backend* (servidor)**.
- Sigue el **principio del menor privilegio**.
- Los permisos de un usuario o proceso se mantienen del lado del servidor (*cookies*/sesión) o del lado del cliente (*tokens*).

### 2. ¿Qué es OAuth (Open Authorization)?

Características ([[6.- Autorización.pdf#page=4|diapositiva 4]]):

- Estándar abierto que define flujos de autorización para aplicaciones web, de escritorio o móviles.
- Permite pasar la autorización de un usuario de un sitio a otro **sin compartir las credenciales** ni la identidad digital.
- Define flujos llamados ***grant types*** para realizar el proceso de autorización.
- No define un proceso de registro de usuario.
- **No define el uso de [[JWT|JSON Web Tokens]]** (los tokens pueden ser opacos o JWT según la implementación).
- La versión actual mencionada en clase es la **2** ([[OAuth 2.0]]), usada por Amazon, LinkedIn, Google, PayPal, etc. *(En el slide: «Linkedin» y «Paypal».)*

![[ed4-c6-p05-diagrama-oauth.png]]
Diagrama de interacción de [[OAuth 2.0]] usando el ejemplo de *LinkedIn* queriendo leer contactos de *Google Contact*: (1) el usuario accede a LinkedIn; (2) hace clic en buscar contactos y se redirige al login de Google (*Authorization Server*); (3) Google pide credenciales al usuario; (4) el usuario las envía a Google; (5) el *Authorization Server* envía un código de autorización a LinkedIn; (6) LinkedIn intercambia el código por tokens de acceso; (7) Google devuelve los tokens de acceso; (8) LinkedIn usa el token para consultar los contactos en el *Resource Server* (*Google Contact*). Fuente: [[6.- Autorización.pdf#page=5]] (diapositiva 5).

> [!note] Agregado por el agente
> En el diagrama original, las flechas 2 y 5 se dibujan directamente entre *Aplicación A (LinkedIn)* y *Authorization Server (Google)* por simplicidad visual, pero en el flujo real de *Authorization Code* la redirección del navegador (paso 2) y la entrega del código (paso 5) pasan a través del *Browser*.

### 3. OAuth vs. OpenID

Comparativa tomada literalmente de la diapositiva 6 ([[6.- Autorización.pdf#page=6|diapositiva 6]]):

| [[OAuth 2.0\|OAuth]] | [[OpenID Connect\|OpenID]] |
|---|---|
| Es un estándar de **autorización** | Es un estándar de **autenticación** |
| No define el formato para la emisión de tokens | Usa **[[JWT]]** para emisión de tokens |
| Permite a una aplicación actuar a nombre del usuario | Define un protocolo de ***discovery*** |
| Tokens de larga duración | Tokens de corta duración |

> [!note] Agregado por el agente
> Sobre la última fila («Tokens de larga duración» vs. «Tokens de corta duración»): la diapositiva sintetiza esa distinción, pero en la práctica moderna de [[OAuth 2.0]] los ***access tokens*** suelen ser también de **corta duración**, mientras que los ***refresh tokens*** son los de larga duración para renovar el acceso sin pedir credenciales nuevamente.

### 4. Audiencias y Scopes en JWT

Ambos conceptos conforman [[Audiencias y Scopes en JWT]] y **deben ser validados del lado del servidor** ([[6.- Autorización.pdf#page=7|diapositivas 7–8]]):

- **Audiencia (`audience` o `aud`)**: define el **recurso del servidor** con el que el usuario va a interactuar. *(En el slide: «el recurso del servidor que el usuario va a interactuar».)*
- **Scopes (`scope` o `scp`)**: define los **permisos del servidor** que el usuario o el cliente tiene habilitados. *(En el slide: «tiene habilitado».)*

![[ed4-c6-p07-audiencias-jwt.png]]
Ejemplo de *payload* [[JWT]] con el *claim* `aud` (`https://myapi.example.com`), indicando qué [[API]] debe aceptar y validar este token. Fuente: [[6.- Autorización.pdf#page=7]] (diapositiva 7).

![[ed4-c6-p08-scopes-jwt.png]]
Ejemplo de *payload* [[JWT]] incorporando el *claim* `scope` (`"read:users add:users"`), que enumera los permisos habilitados para operar sobre el recurso indicado en `aud`. Fuente: [[6.- Autorización.pdf#page=8]] (diapositiva 8).

### 5. Repaso arquitectónico: B2C, B2B y delegación del servidor de autorización

Las diapositivas 9, 10 y 11 repiten exactamente los mismos diagramas y listas de responsabilidades ya presentados en la Clase 5 ([[5.- Autenticación en APIs.pdf#page=5|Clase 5, diapositivas 5–7]]):

- **B2C** ([[6.- Autorización.pdf#page=9|diapositiva 9]]): ver `![[ed4-c5-p05-autenticacion-b2c.png]]` en la Clase 5.
- **B2B** ([[6.- Autorización.pdf#page=10|diapositiva 10]]): ver `![[ed4-c5-p06-autenticacion-b2b.png]]` en la Clase 5.
- **Delegar el servidor de autorización** en un [[Proveedor de Identidad (IdP)]] ([[6.- Autorización.pdf#page=11|diapositiva 11]]): ver `![[ed4-c5-p07-delegar-servidor-autorizacion.png]]` en la Clase 5.

### 6. Roles o permisos en APIs

Según la diapositiva 12 ([[6.- Autorización.pdf#page=12|diapositiva 12]]):

- Crear un *custom claim* indicando el nombre del **rol** en el [[JWT]].
- Crear un *custom claim* indicando todos los ***scopes*** / permisos en el JWT a los que el usuario tiene acceso.
- **Debe ser validado del lado del servidor.**

![[ed4-c6-p12-roles-permisos-jwt.png]]
Ejemplo de *payload* [[JWT]] con *custom claims* de [[Autorización]]: `"permission": "read:users add:users"` y `"role": "admin"`. *(Nota: el texto del slide habla de *scopes*, mientras que el JSON usa la clave en singular `permission`.)* Fuente: [[6.- Autorización.pdf#page=12]] (diapositiva 12).

> [!note] Agregado por el agente
> **Error tipográfico en las imágenes de las diapositivas 7, 8 y 12:** en los tres *payloads* de ejemplo falta la **comilla doble de cierre (`"`)** al final del valor de `"aud": "https://myapi.example.com`, lo que haría inválido el JSON si se copiara literal. La forma válida es `"aud": "https://myapi.example.com"`.

## Preguntas de repaso

> [!question]- ¿Qué diferencia hay entre Autenticación y Autorización?
> La [[Autenticación]] (Clase 5) identifica **quién** es el usuario o servicio; la [[Autorización]] (Clase 6) valida en el *backend* **a qué recursos y acciones tiene permiso** de acceder, siguiendo el principio del menor privilegio ([[6.- Autorización.pdf#page=3|diapositiva 3]]).

> [!question]- ¿Cuál es la diferencia fundamental entre OAuth 2.0 y OpenID Connect?
> [[OAuth 2.0]] es un estándar de **autorización** (no define formato de token y permite a una app actuar en nombre del usuario), mientras que [[OpenID Connect]] es un estándar de **autenticación** construido sobre OAuth que emite tokens en formato [[JWT]] y define un protocolo de *discovery* ([[6.- Autorización.pdf#page=6|diapositiva 6]]).

> [!question]- ¿Qué función cumplen `aud` y `scope` dentro de un JWT?
> `aud` (*audience*) identifica el recurso/API del servidor destinatario del token; `scope` (o `scp`) lista los permisos habilitados para ese usuario o cliente. Ambos pertenecen a [[Audiencias y Scopes en JWT]] y deben validarse siempre del lado del servidor ([[6.- Autorización.pdf#page=7|diapositivas 7–8]]).

> [!question]- ¿Qué modelos de control de acceso menciona la Clase 6 y cuál destaca como el más usado?
> Menciona **DAC**, **RBAC** y **ABAC**, destacando a [[Control de acceso basado en roles (RBAC)|RBAC]] (*Role Based Access Control*) como el más utilizado actualmente ([[6.- Autorización.pdf#page=3|diapositiva 3]]).
