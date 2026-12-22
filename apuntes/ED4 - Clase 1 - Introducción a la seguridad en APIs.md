---
tipo: apunte
materia: Seguridad en APIs
fuente: "[[1.- Introducción a la seguridad en APIs.pdf]]"
---
# ED4 — Clase 1: Introducción a la seguridad en APIs

Docente: **Arsenio Aguirre** (especialista en Identity and Access Management, desarrollo y seguridad de APIs; contacto `arsenio@aaaguirrep.dev`). Materia indicada en portada: *DevSecOps Cloud Security* ([[1.- Introducción a la seguridad en APIs.pdf#page=1|diapositivas 1–2]]).

## Ideas principales

- Esta presentación funciona como **hoja de ruta del módulo**: enumera los bloques temáticos que se desarrollan en las clases siguientes sobre seguridad en [[API|APIs]] dentro de un contexto de [[DevSecOps]].
- El recorrido parte de la evolución de [[Arquitectura monolítica|arquitecturas monolíticas]] hacia [[Microservicios]] con [[Docker]], continúa con fundamentos y patrones de [[API]] (incluyendo [[Backend for Frontend (BFF)]]), profundiza en [[JWT]] y los mecanismos de [[Autenticación]] y [[Autorización]].
- También prevé dos bloques finales —arquitectura de referencia con [[API Gateway]] y [[Proveedor de Identidad (IdP)]] internos/externos, y [[OWASP API Security Top 10]]— que aparecen en el temario de esta clase pero no cuentan con diapositivas propias en los 6 archivos PDF asignados.

## Desarrollo

### 1. De arquitecturas monolíticas a arquitecturas con microservicios

Temas previstos ([[1.- Introducción a la seguridad en APIs.pdf#page=3|diapositiva 3]]):

- ¿Qué son [[Microservicios|microservicios]]?
- ¿Qué son arquitecturas monolíticas ([[Arquitectura monolítica]])?
- ¿Qué son arquitecturas con microservicios?
- ¿Qué es [[Docker]]?

Desarrollado en: `ED4 - Clase 2 - De arquitectura monolítica a microservicios`.

### 2. Application Programming Interface (API)

Temas previstos ([[1.- Introducción a la seguridad en APIs.pdf#page=4|diapositiva 4]]):

- ¿Qué es una [[API]]?
- [[Métodos HTTP]]
- [[Códigos de estado HTTP]]
- Seguridad en APIs
- [[Backend for Frontend (BFF)]]
- Ejemplos de APIs

> [!note] Agregado por el agente
> En la diapositiva 4 el título dice *Application Program Interface (API)* (y el ítem figura como *Códigos de estados HTTP*). La forma estándar en inglés es *Application Programming Interface (API)*, como se escribe correctamente en la Clase 3 ([[3.- Trabajando con APIs.pdf#page=3|diapositiva 3]]).

Desarrollado en: `ED4 - Clase 3 - Trabajando con APIs`.

### 3. JSON Web Tokens (JWT)

Temas previstos ([[1.- Introducción a la seguridad en APIs.pdf#page=5|diapositiva 5]]):

- ¿Qué es [[JWT]]?
- ¿Dónde se usa JWT?
- Formato

Desarrollado en: `ED4 - Clase 4 - JSON Web Tokens (JWT)`.

### 4. Autenticación

Temas previstos ([[1.- Introducción a la seguridad en APIs.pdf#page=6|diapositiva 6]]):

- ¿Qué es [[Autenticación|autenticación]]?
- [[Proveedor de Identidad (IdP)|Proveedor de identidad]]
- [[Single Sign-On (SSO)]] ([[SAML]] u [[OpenID Connect|OpenID]])
- [[Social Login|Social logins]]
- Sesiones

Desarrollado en: `ED4 - Clase 5 - Autenticación en APIs`.

### 5. Autorización

Temas previstos ([[1.- Introducción a la seguridad en APIs.pdf#page=7|diapositiva 7]]):

- [[OAuth 2.0]]
- Roles
- Audiencias y scopes ([[Audiencias y Scopes en JWT]])
- Monetización de APIs

> [!note] Agregado por el agente
> El punto **Monetización de APIs** aparece listado en el temario de la Clase 1, pero no tiene diapositivas dedicadas en el PDF de Clase 6 (`6.- Autorización.pdf`).

Desarrollado en: `ED4 - Clase 6 - Autorización`.

### 6. Arquitectura de referencia

Temas previstos ([[1.- Introducción a la seguridad en APIs.pdf#page=8|diapositiva 8]]):

- [[API Gateway]] externo
- [[Proveedor de Identidad (IdP)|IdP]] externo (en el slide escrito *IDP Externo*)
- *Developer portal*
- [[API Gateway]] interno
- [[Proveedor de Identidad (IdP)|IdP]] interno (en el slide escrito *IDP Interno*)

> [!note] Agregado por el agente
> No se incluyó un PDF específico de **Arquitectura de referencia** entre los archivos asignados de ED4. Queda registrado como tema planificado en la hoja de ruta del módulo.

### 7. OWASP API Security Top 10

Temas previstos ([[1.- Introducción a la seguridad en APIs.pdf#page=9|diapositiva 9]]):

- ¿Qué es OWASP?
- ¿Qué es [[OWASP API Security Top 10|OWASP API Security]]?

> [!note] Agregado por el agente
> No se incluyó un PDF específico de **OWASP API Security Top 10** entre los archivos asignados de ED4. Queda registrado como tema planificado en la hoja de ruta del módulo.

## Preguntas de repaso

> [!question]- ¿Cuál es la secuencia temática general que propone ED4 para estudiar seguridad en APIs?
> Comienza por la arquitectura (de [[Arquitectura monolítica]] a [[Microservicios]] y [[Docker]]), sigue con fundamentos y seguridad de [[API]] (incluyendo [[Backend for Frontend (BFF)]]), continúa con [[JWT]], [[Autenticación]] ([[Proveedor de Identidad (IdP)]], [[Single Sign-On (SSO)]], [[SAML]], [[OpenID Connect|OpenID]], [[Social Login]]) y [[Autorización]] ([[OAuth 2.0]], roles, [[Audiencias y Scopes en JWT]]), y finaliza con una arquitectura de referencia y [[OWASP API Security Top 10]].

> [!question]- ¿Qué componentes distingue el temario dentro de la arquitectura de referencia?
> [[API Gateway]] externo, [[Proveedor de Identidad (IdP)]] externo, *Developer portal*, [[API Gateway]] interno y [[Proveedor de Identidad (IdP)]] interno ([[1.- Introducción a la seguridad en APIs.pdf#page=8|diapositiva 8]]).

> [!question]- ¿Qué temas del temario de Clase 1 no tienen diapositivas propias en los 6 PDFs procesados?
> Monetización de APIs (mencionado en Autorización), Arquitectura de referencia (diapositiva 8) y [[OWASP API Security Top 10]] (diapositiva 9). Además, en Clase 4 las diapositivas de [[HMAC]] y [[RSASSA]] contienen solo el título.
