---
tipo: concepto
aliases: [DockerHub]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Docker Hub

[[Docker Registry]] público y gratuito (`hub.docker.com`) donde se alojan y comparten imágenes oficiales y de la comunidad, como `hello-world` o `seqvence/static-site` utilizadas en los laboratorios del curso.

## Explicación
Actúa como el repositorio predeterminado desde el cual [[Docker]] descarga imágenes cuando no se especifica un registro privado alternativo. Permite descubrir imágenes base verificadas, consultar etiquetas (*tags*) y publicar repositorios propios. En la diapositiva 16 del PDF aparece con la errata «DocekerHub».

## Relaciones
- Es un [[Docker Registry]]: implementación pública oficial de registro de imágenes.
- Aloja [[Imagen de Docker]]: provee las imágenes base empleadas en los ejercicios de [[Docker]].

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=15]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=16]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=22]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=24]]

> [!question]- ¿Qué ocurre si ejecutás `docker run hello-world` sin haber descargado previamente la imagen?
> El Docker Engine busca la imagen en local y, al no encontrarla, la descarga automáticamente desde Docker Hub antes de crear y ejecutar el contenedor.
