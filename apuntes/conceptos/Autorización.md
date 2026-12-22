---
tipo: concepto
aliases: [AuthZ, Control de acceso]
materia: [Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# Autorización

Proceso ejecutado del lado del servidor (backend) para validar si un usuario o proceso previamente identificado tiene permiso para acceder a un recurso o ejecutar una acción. Debe regirse por el **principio del menor privilegio**.

## Explicación
La Clase 6 de *Seguridad en APIs* menciona tres modelos clásicos de control de acceso: DAC (*Discretionary Access Control*), [[Control de acceso basado en roles (RBAC)|RBAC]] (el más utilizado actualmente) y ABAC (*Attribute-Based Access Control*). Los permisos pueden mantenerse en el servidor (asociados a una cookie de sesión) o viajar firmados hacia el cliente en tokens como [[JWT]] mediante [[Audiencias y Scopes en JWT]] y *custom claims*.

## Relaciones
- Sigue a [[Autenticación]]: verifica qué puede hacer una identidad ya validada.
- Estandarizada para acceso delegado por [[OAuth 2.0]]: permite actuar en nombre del usuario sin compartir sus credenciales.
- Implementada habitualmente con [[Control de acceso basado en roles (RBAC)]]: asigna permisos a partir de roles.
- Representada mediante [[Audiencias y Scopes en JWT]]: claims `aud`, `scope`, `role` y `permission` validados en el backend.
- Cuando se deniega en una API devuelve `403 Forbidden` ([[Códigos de estado HTTP]]).
- Integrada en [[IAM (Gestión de Identidad y Acceso)]]: define qué acciones tiene permitidas cada identidad en entornos cloud (ED5, p. 17).

## Fuentes
- [[6.- Autorización.pdf#page=3]]
- [[6.- Autorización.pdf#page=4]]
- [[6.- Autorización.pdf#page=12]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=17]]

> [!question]- ¿Dónde debe validarse siempre la autorización y bajo qué principio?
> Siempre del lado del servidor (backend), siguiendo el principio del menor privilegio (otorgar solo los permisos mínimos necesarios).
