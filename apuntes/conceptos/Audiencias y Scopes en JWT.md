---
tipo: concepto
aliases: [aud, scope, scp, Audiencia, Scopes]
materia: [Seguridad en APIs]
estado: por-repasar
---
# Audiencias y Scopes en JWT

Claims clave de [[Autorización]] incluidos en el *payload* de un [[JWT]]: **`aud`** (*audience*) identifica el recurso o servidor con el que el token está autorizado a interactuar, y **`scope`** (o `scp`) enumera los permisos habilitados para el usuario o cliente.

## Explicación
La Clase 6 de *Seguridad en APIs* (pp. 7–8 y 12) recalca que ambos *claims* deben validarse obligatoriamente del lado del servidor en cada petición, para evitar que un token emitido para una API sea reutilizado en otra (`aud`) o para operaciones no permitidas (`scope`). Asimismo, se pueden añadir *custom claims* propios de la aplicación para representar roles o permisos específicos (`role`, `permission`). *(Nota: las capturas originales de pp. 7, 8 y 12 contienen un error de sintaxis JSON al faltar la comilla de cierre en el valor de `"aud"`.)*

## Relaciones
- Transportados en [[JWT]]: residen dentro del *payload* firmado del token.
- Soportan [[Autorización]]: permiten tomar decisiones de acceso por recurso y permiso en el backend.
- Se complementan con [[Control de acceso basado en roles (RBAC)]]: los roles y permisos personalizados pueden viajar junto a `aud` y `scope`.

## Fuentes
- [[6.- Autorización.pdf#page=7]]
- [[6.- Autorización.pdf#page=8]]
- [[6.- Autorización.pdf#page=12]]

> [!question]- ¿Qué ocurre si un servidor valida la firma de un JWT pero omite validar el claim `aud`?
> Podría aceptar un token legítimo emitido para otra API distinta, permitiendo usos indebidos entre servicios.
