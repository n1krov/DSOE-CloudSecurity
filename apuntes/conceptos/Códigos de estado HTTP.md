---
tipo: concepto
aliases: [Códigos de estados HTTP, HTTP status codes]
materia: [Seguridad en APIs]
estado: por-repasar
---
# Códigos de estado HTTP

Códigos numéricos de tres dígitos devueltos por un servidor en respuesta a una petición HTTP para indicar si la operación se procesó con éxito o qué tipo de error ocurrió. Se agrupan en cinco rangos: informativas (100–199), satisfactorias (200–299), redirecciones (300–399), errores de cliente (400–499) y errores de servidor (500–599).

## Explicación
La Clase 3 de *Seguridad en APIs* destaca los códigos más frecuentes en el trabajo con APIs: `200 OK`, `201 Created`, `301`/`302` (redirecciones), `400` (escrito erróneamente `400 OK` en la diapositiva 9; corresponde a `400 Bad Request`), `401 Unauthorized`, `403 Forbidden`, `500 Internal Server Error` y `503 Service Unavailable`.

## Relaciones
- Responden a [[Métodos HTTP]]: comunican el resultado de cada operación sobre una [[API]].
- Señalan fallos de [[Autenticación]] (`401 Unauthorized`): indican que el cliente no se identificó correctamente.
- Señalan fallos de [[Autorización]] (`403 Forbidden`): indican que el cliente autenticado carece de permisos para ese recurso.

## Fuentes
- [[3.- Trabajando con APIs.pdf#page=7]]
- [[3.- Trabajando con APIs.pdf#page=8]]
- [[3.- Trabajando con APIs.pdf#page=9]]

> [!question]- ¿Qué diferencia hay entre devolver un código `401` y un código `403` en una API?
> `401 Unauthorized` indica falta o invalidez de [[Autenticación]] (no se sabe quién es el cliente); `403 Forbidden` indica falta de [[Autorización]] (el cliente fue identificado pero no tiene permiso para acceder al recurso).
