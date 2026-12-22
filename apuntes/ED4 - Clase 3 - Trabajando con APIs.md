---
tipo: apunte
materia: Seguridad en APIs
fuente: "[[3.- Trabajando con APIs.pdf]]"
---
# ED4 — Clase 3: Trabajando con APIs

Docente: **Arsenio Aguirre** — *DevSecOps Cloud Security* ([[3.- Trabajando con APIs.pdf#page=1|diapositiva 1]]).

## Ideas principales

- Una [[API]] es una interfaz o capa de abstracción con *endpoints* que permite la comunicación entre aplicaciones, usando principalmente JSON sobre HTTP.
- Los [[Métodos HTTP]] (*verbos*) definen la acción sobre un recurso (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), y los [[Códigos de estado HTTP]] comunican el resultado de la operación por rangos (100–599).
- La seguridad de APIs apunta a proteger la **confidencialidad, integridad y disponibilidad** usando tokens ([[API Key]], Basic Auth, [[OAuth 2.0|OAuth]]), cifrado TLS y límites de consumo (*rate limiting*).
- El patrón [[Backend for Frontend (BFF)]] agrega una capa intermedia por tipo de cliente (Android, iOS, Web) delante de los microservicios de negocio para desacoplar la lógica específica de cada cliente sin duplicar servicios ni lógica de datos.

## Desarrollo

### 1. ¿Qué es una Application Programming Interface (API)?

Características ([[3.- Trabajando con APIs.pdf#page=3|diapositiva 3]]):

- Es una interfaz: una capa de abstracción para que se comuniquen dos aplicaciones.
- Es un conjunto de definiciones y protocolos para diseñar e integrar el software de aplicaciones.
- Proporciona funciones de uso general para consumir ciertos servicios.
- Contiene *endpoints* que permiten el uso de los recursos habilitados.
- Pueden ser **públicas** (gratuitas y pagas) o **privadas**.
- El formato más usado para enviar datos es **JSON**.

### 2. Métodos HTTP

Los [[Métodos HTTP]] (también llamados **verbos HTTP**) definen la acción a realizar sobre un recurso específico e indican al servidor cómo tratar la petición. Un solo *endpoint* de una [[API]] puede aceptar diferentes métodos ([[3.- Trabajando con APIs.pdf#page=4|diapositiva 4]]).

Los métodos presentados y su equivalencia en SQL según la diapositiva 5 ([[3.- Trabajando con APIs.pdf#page=5|diapositiva 5]]):

| Método | Uso según la diapositiva | Equivalente SQL en el slide |
|---|---|---|
| `GET` | Consultar recursos en el servidor | `SELECT` |
| `POST` | Crear un nuevo registro en el servidor | `INSERT` |
| `PUT` | Actualizar un registro **completo** en el servidor | `UPDATE` |
| `PATCH` | Actualizar **parcialmente** un registro en el servidor | `DELETE` *(error en el slide)* |
| `DELETE` | Eliminar datos en el servidor | `DELETE` |

> [!note] Agregado por el agente
> **Error tipográfico en la diapositiva 5:** junto a `PATCH` dice `→ DELETE`, cuando por su propia definición («actualizar parcialmente un registro en el servidor») corresponde a `→ UPDATE`.

Demo anunciada en diapositiva 6: **«Demo de métodos HTTP»** (sin capturas en el PDF).

### 3. Códigos de estado HTTP

Los [[Códigos de estado HTTP]] indican si una operación se procesó satisfactoriamente en el servidor. Se agrupan en cinco clases ([[3.- Trabajando con APIs.pdf#page=7|diapositiva 7]]):

- **100–199**: respuestas informativas.
- **200–299**: respuestas satisfactorias.
- **300–399**: redirecciones.
- **400–499**: errores de cliente.
- **500–599**: errores de servidor.

Ejemplos clave del material ([[3.- Trabajando con APIs.pdf#page=8|diapositivas 8–9]]):

- **Satisfactorias**
  - `200 OK`: la solicitud ha tenido éxito.
  - `201 Created`: la solicitud ha tenido éxito y se creó un nuevo recurso.
- **Redirecciones**
  - `301 Moved Permanently`: el recurso solicitado ha sido cambiado (permanentemente).
  - `302 Found`: el recurso solicitado ha sido cambiado temporalmente.
- **Errores de cliente**
  - `400 OK` *(error en el slide)*: el servidor no pudo interpretar el *request*.
  - `401 Unauthorized`: es necesario autenticar para obtener la respuesta solicitada.
  - `403 Forbidden`: el cliente no posee los permisos necesarios.
- **Errores de servidor**
  - `500 Internal Server Error`: el servidor no puede manejar la solicitud.
  - `503 Service Unavailable`: el servidor se encuentra caído por mantenimiento.

> [!note] Agregado por el agente
> **Error tipográfico en la diapositiva 9:** el código `400` aparece escrito como `400 OK`, pero el nombre correcto según el estándar HTTP es **`400 Bad Request`**. Además, conviene recordar la distinción práctica entre `401 Unauthorized` (falta [[Autenticación]] válida) y `403 Forbidden` (el usuario está identificado pero falla la [[Autorización]]).

Demo anunciada en diapositiva 10: **«Demo de códigos de estados HTTP»** (sin capturas en el PDF).

### 4. Seguridad en APIs

Una [[API]] vulnerable puede divulgar información crítica de los usuarios. El material recuerda los tres **pilares de la seguridad** ([[3.- Trabajando con APIs.pdf#page=11|diapositiva 11]]):

- **Confidencialidad**
- **Integridad**
- **Disponibilidad**

Medidas recomendadas en la diapositiva 12 ([[3.- Trabajando con APIs.pdf#page=12|diapositiva 12]]):

- Utilizar tokens de seguridad:
  - [[API Key|API Keys]]
  - Autenticación básica: `Basic base64(usuario:password)`
  - Token de autenticación: [[OAuth 2.0|OAuth]] *(en el slide: «Oauth»)*
- Cifrar datos en tránsito mediante **TLS**.
- Usar **límites de consumo de APIs** (*rate limiting* / cuotas).

> [!note] Agregado por el agente
> La autenticación básica solo codifica `usuario:password` en **Base64** (no lo cifra): cualquiera que intercepte la cabecera puede decodificarla trivialmente. Por eso nunca debe usarse sin **TLS** (HTTPS).

Demo anunciada en diapositiva 13: **«Demo de seguridad en APIs»** (sin capturas en el PDF).

### 5. Backend for Frontend (BFF)

El patrón [[Backend for Frontend (BFF)]] es una arquitectura orientada a ([[3.- Trabajando con APIs.pdf#page=14|diapositiva 14]]):

- Mejorar la experiencia del usuario.
- Independizar los diferentes clientes que consumen las [[API|APIs]] (Android, iOS, Web).
- Enviar lógica de *frontend* hacia los diferentes clientes.
- Actuar como un **proxy** entre el cliente y los servicios internos.
- Facilitar implementar cambios sin impactar a los clientes finales. *(En el slide: «sin impactar los clientes finales».)*

La evolución del problema a la solución se ilustra en tres diagramas:

![[ed4-c3-p15-bff-problema.png]]
**Problema:** conviven múltiples clientes (Android, iOS y Web/CDN) frente a un único [[API Gateway]] y un solo microservicio *Transferencias* conectado a la base de datos. Cada tipo de cliente tiene necesidades distintas de datos y experiencia, lo que dificulta atenderlos a todos desde un único servicio sin acoplamiento. Fuente: [[3.- Trabajando con APIs.pdf#page=15]] (diapositiva 15).

![[ed4-c3-p16-bff-solucion-a.png]]
**Solución A (no óptima / acoplada):** crear una copia del microservicio de negocio por cada cliente (*Transferencias Android*, *Transferencias iOS*, *Transferencias Web*) que acceden directamente a la misma base de datos. Resuelve la separación de clientes pero duplica la lógica de negocio y el acceso a datos. Fuente: [[3.- Trabajando con APIs.pdf#page=16]] (diapositiva 16).

![[ed4-c3-p17-bff-solucion-b.png]]
**Solución (BFF):** se introduce una **Capa de microservicios BFF** (*BFF Android*, *BFF iOS*, *BFF Web*) detrás del `API Gateway BFF`. Cada BFF adapta la respuesta para su cliente y delega la lógica central en la **Capa de microservicios Negocio** (*Transferencias*, *Pagos*), que es la única que accede a la base de datos. En el slide el título figura solo como *Backend for frontend - Solución* (sin la letra «B»). Fuente: [[3.- Trabajando con APIs.pdf#page=17]] (diapositiva 17).

Demo anunciada en diapositiva 18: **«Demo de backend for frontend»** (sin capturas en el PDF).

### 6. Ejemplos de APIs públicas reales

La diapositiva 19 enlaza a documentación oficial de tres APIs ([[3.- Trabajando con APIs.pdf#page=19|diapositiva 19]]):

- **PayPal** (*Payment gateway*): `https://developer.paypal.com/api/rest`
- **Stripe** (*Payment gateway*): `https://stripe.com/docs/api`
- **GitLab** (*Code repository*): `https://docs.gitlab.com/ee/api/index.html`

## Preguntas de repaso

> [!question]- ¿Qué diferencia hay entre `PUT` y `PATCH`?
> `PUT` se usa para actualizar un registro **completo** en el servidor, mientras que `PATCH` sirve para actualizarlo de forma **parcial**. Ambos equivalen a una operación `UPDATE` (aunque la diapositiva 5 contenga el error de poner `DELETE` junto a `PATCH`) ([[3.- Trabajando con APIs.pdf#page=5|diapositiva 5]]).

> [!question]- ¿Qué indican los códigos `400`, `401` y `403`?
> `400 Bad Request` (escrito erróneamente como `400 OK` en la diapositiva 9) indica que el servidor no pudo interpretar la petición; `401 Unauthorized` señala que hace falta autenticarse; `403 Forbidden` indica que el cliente no posee los permisos necesarios ([[3.- Trabajando con APIs.pdf#page=9|diapositiva 9]]).

> [!question]- ¿Qué ventaja aporta la capa BFF (Solución B) frente a duplicar microservicios por cliente (Solución A)?
> En la Solución A se duplica la lógica de negocio y el acceso a la base de datos (*Transferencias Android/iOS/Web*). Con [[Backend for Frontend (BFF)]], los servicios BFF actúan como proxy adaptado a cada cliente y reutilizan una única capa de microservicios de negocio ([[3.- Trabajando con APIs.pdf#page=16|diapositivas 16–17]]).

> [!question]- ¿Qué mecanismos de seguridad básica para APIs enumera la Clase 3?
> Tokens de seguridad ([[API Key]], `Basic base64(usuario:password)`, [[OAuth 2.0|OAuth]]), cifrado de datos en tránsito con **TLS** y **límites de consumo** (*rate limiting*) para proteger confidencialidad, integridad y disponibilidad ([[3.- Trabajando con APIs.pdf#page=11|diapositivas 11–12]]).
