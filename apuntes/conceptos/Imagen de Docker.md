---
tipo: concepto
aliases: [Imagen, Imágenes de Docker, Docker Image]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Imagen de Docker

Plantilla inmutable y portable que contiene el código de una aplicación junto con sus librerías, dependencias y configuración necesaria para ejecutarse. A partir de una misma imagen se pueden instanciar múltiples [[Contenedor|contenedores]] idénticos.

## Explicación
Las imágenes se identifican y versionan mediante etiquetas (*tags*) y se almacenan localmente en el host de Docker o de forma remota en un [[Docker Registry]] como [[Docker Hub]]. Cuando se ejecuta `docker run` sobre una imagen que no existe localmente, Docker la descarga automáticamente del registro antes de iniciar el contenedor; si ya está descargada, la reutiliza. Los cambios escritos en tiempo de ejecución dentro del contenedor no alteran la imagen base.

## Relaciones
- Genera [[Contenedor|contenedores]]: el comando `RUN` instancia un contenedor a partir de la imagen.
- Se construye desde [[Dockerfile]]: el proceso `BUILD` empaqueta las instrucciones en una imagen.
- Se almacena y distribuye en [[Docker Registry]] y [[Docker Hub]]: se publica con `push` y se descarga con `pull`.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=14]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=15]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=17]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=22]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=13]]

> [!question]- ¿Los cambios realizados dentro de un contenedor en ejecución modifican la imagen de Docker original?
> No. La imagen es inmutable; las escrituras hechas en el contenedor quedan confinadas a su propia capa y no alteran la imagen base.
