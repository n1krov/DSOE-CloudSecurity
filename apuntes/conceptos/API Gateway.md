---
tipo: concepto
aliases: [API Gateway BFF, API Gateway externo, API Gateway interno]
materia: [Seguridad en APIs]
estado: por-repasar
---
# API Gateway

Componente intermedio que actúa como punto único de entrada para las peticiones de clientes o servicios consumidores, encargándose de enrutar el tráfico JSON hacia los [[Microservicios]] o [[Backend for Frontend (BFF)|BFFs]] internos correspondientes.

## Explicación
En la hoja de ruta de la Clase 1 de *Seguridad en APIs* (p. 8) se distinguen el *API Gateway externo* y el *API Gateway interno*. En las arquitecturas de las Clases 2 a 6, aparece tanto delante de microservicios de negocio como en el patrón `API Gateway BFF`, tanto para flujos B2C como B2B, y en esquemas donde la autenticación se delega en un [[Proveedor de Identidad (IdP)]] externo.

## Relaciones
- Enruta tráfico hacia [[Microservicios]] y [[Backend for Frontend (BFF)]]: desacopla a los clientes de la topología interna del backend.
- Interactúa con [[Proveedor de Identidad (IdP)]]: en la arquitectura delegada, los clientes obtienen primero el token en el IdP antes de invocar el API Gateway.
- Expone y protege [[API|APIs]]: concentra controles transversales en la frontera del sistema.

## Fuentes
- [[1.- Introducción a la seguridad en APIs.pdf#page=8]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=10]]
- [[3.- Trabajando con APIs.pdf#page=17]]
- [[5.- Autenticación en APIs.pdf#page=5]]
- [[5.- Autenticación en APIs.pdf#page=6]]
- [[5.- Autenticación en APIs.pdf#page=7]]

> [!question]- ¿Qué función cumple un API Gateway frente a una arquitectura de microservicios?
> Ofrece un punto de entrada unificado que recibe las solicitudes de los clientes y las enruta hacia el microservicio o BFF adecuado sin exponer directamente la red interna.
