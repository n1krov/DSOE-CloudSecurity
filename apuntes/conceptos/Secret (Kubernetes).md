---
tipo: concepto
aliases: [Secret, Secrets]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Secret (Kubernetes)

Objeto de [[Kubernetes]] destinado a almacenar y gestionar información sensible (como contraseñas de bases de datos o credenciales) de forma desacoplada de las imágenes de contenedor.

## Explicación
En el módulo ED2 no tiene una diapositiva textual dedicada, pero aparece representado explícitamente en el diagrama de arquitectura multicapa de la diapositiva 60 (`ed2-p060-app-frontend-backend-pvc.png`), donde media entre el *web front-end* y la base de datos *back-end* expuesta por un `Service :3306`.

## Relaciones
- Protege cargas en [[Pod|pods]] y [[Deployment|deployments]]: entrega credenciales sin incrustarlas en una [[Imagen de Docker]].

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=60]]

> [!question]- ¿Qué función cumple un `Secret` en la arquitectura multicapa mostrada en la diapositiva 60?
> Permite suministrar datos sensibles (como las credenciales de conexión a la base de datos) de forma separada del código e imagen del frontend.
