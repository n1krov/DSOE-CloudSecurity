---
tipo: concepto
aliases: [Application Programming Interface, Application Program Interface, APIs]
materia: [Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# API

Sigla de *Application Programming Interface* (Interfaz de Programación de Aplicaciones): capa de abstracción con definiciones, protocolos y *endpoints* que permite la comunicación y el intercambio de datos entre dos aplicaciones o servicios.

## Explicación
En el módulo *Seguridad en APIs* (Clase 3), las APIs se describen como contratos que pueden ser públicos (gratuitos o pagos) o privados, utilizando habitualmente JSON como formato de intercambio. Su protección se apoya en los tres pilares clásicos de la seguridad de la información: confidencialidad, integridad y disponibilidad. Entre los ejemplos reales citados figuran las APIs de PayPal, Stripe y GitLab.

## Relaciones
- Usa [[Métodos HTTP]]: determinan la acción que se ejecuta sobre cada recurso o *endpoint*.
- Responde con [[Códigos de estado HTTP]]: indican si la operación tuvo éxito o el tipo de error.
- Se protege con [[API Key]], [[JWT]], [[Autenticación]], [[Autorización]] y [[OAuth 2.0]]: controles de acceso e identidad.
- Se expone mediante [[API Gateway]] y [[Backend for Frontend (BFF)]]: centralizan el enrutamiento y la adaptación por cliente.
- Evalúa riesgos con [[OWASP API Security Top 10]]: marco específico de vulnerabilidades en APIs (listado en temario).
- Superficie de ataque en [[Pentesting Cloud]]: ED5 (p. 46) enumera las API inseguras (uso incorrecto de `PUT`, `POST` y `DELETE`) como causa de compromiso de cuentas cloud.

## Fuentes
- [[3.- Trabajando con APIs.pdf#page=3]]
- [[3.- Trabajando con APIs.pdf#page=11]]
- [[3.- Trabajando con APIs.pdf#page=12]]
- [[3.- Trabajando con APIs.pdf#page=19]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=46]]

> [!question]- ¿Qué tres pilares de seguridad busca proteger una API según la Clase 3?
> Confidencialidad, integridad y disponibilidad.
