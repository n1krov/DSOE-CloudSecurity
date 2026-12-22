---
tipo: concepto
aliases: [RBAC, Role Based Access Control]
materia: [Seguridad en APIs]
estado: por-repasar
---
# Control de acceso basado en roles (RBAC)

Modelo de [[Autorización]] que asigna permisos a roles (en lugar de asignarlos individualmente a cada usuario), señalado en la Clase 6 de *Seguridad en APIs* como el modelo más utilizado actualmente junto a menciones de DAC y ABAC.

## Explicación
En APIs que utilizan [[JWT]], el material muestra cómo incluir el rol dentro de un *custom claim* (por ejemplo, `"role": "admin"`) junto con permisos específicos (`"permission": ...`) para que el backend valide el acceso sin consultar un almacén central de sesiones en cada petición.

## Relaciones
- Implementa [[Autorización]]: estructura y simplifica la gestión del control de acceso.
- Puede transportarse en [[JWT]]: junto a [[Audiencias y Scopes en JWT]] mediante *custom claims*.

## Fuentes
- [[6.- Autorización.pdf#page=3]]
- [[6.- Autorización.pdf#page=12]]

> [!question]- ¿Cómo se representa un rol dentro de un JWT según el ejemplo de la Clase 6?
> Mediante un *custom claim* en el payload (por ejemplo, `"role": "admin"`), que debe ser verificado siempre por el servidor.
