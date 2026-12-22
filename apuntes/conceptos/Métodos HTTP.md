---
tipo: concepto
aliases: [Verbos HTTP]
materia: [Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# Métodos HTTP

Verbos definidos por el protocolo HTTP que especifican la acción que se desea realizar sobre un recurso concreto en un *endpoint* de una [[API]]. Un mismo *endpoint* puede aceptar distintos métodos según la operación solicitada.

## Explicación
La Clase 3 de *Seguridad en APIs* (pp. 4–5) mapea los cinco verbos principales a operaciones equivalentes en bases de datos (SQL):
- `GET`: consultar recursos (`SELECT`).
- `POST`: crear recursos (`INSERT`).
- `PUT`: actualizar un recurso completo (`UPDATE`).
- `PATCH`: actualizar parcialmente un recurso (el slide original lo asocia erróneamente a `DELETE`, pero corresponde a `UPDATE` parcial).
- `DELETE`: eliminar recursos (`DELETE`).

## Relaciones
- Operan sobre [[API|APIs]]: definen las acciones permitidas sobre cada *endpoint*.
- Se complementan con [[Códigos de estado HTTP]]: cada petición recibe un código que indica el resultado de la operación.
- Vector de riesgo en [[Pentesting Cloud]]: ED5 (p. 46) advierte que permitir mal uso de `PUT`, `POST` o `DELETE` en APIs cloud puede habilitar carga de *malware* o borrado de datos.

## Fuentes
- [[3.- Trabajando con APIs.pdf#page=4]]
- [[3.- Trabajando con APIs.pdf#page=5]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=46]]

> [!question]- ¿Qué diferencia hay entre los métodos `PUT` y `PATCH`?
> `PUT` reemplaza o actualiza el recurso completo, mientras que `PATCH` realiza una modificación parcial (aunque la diapositiva 5 del PDF lo etiqueta por error como `DELETE`).
