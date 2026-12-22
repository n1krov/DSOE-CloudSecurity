---
tipo: concepto
aliases: [Registro de Docker, Repositorio de imágenes]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Docker Registry

Servicio remoto encargado de almacenar, versionar y distribuir [[Imagen de Docker|imágenes de Docker]] mediante etiquetas (*tags*). Puede ser público (accesible en Internet) o privado (gestionado internamente por una organización).

## Explicación
Al ejecutar `docker pull` o `docker run` de una imagen ausente en local, el [[Docker Engine]] la descarga desde el *registry* configurado. De igual modo, `docker push` publica nuevas versiones de imágenes para compartirlas entre equipos o entornos. El ejemplo público más conocido es [[Docker Hub]].

## Relaciones
- Almacena [[Imagen de Docker]]: centraliza la distribución de imágenes versionadas por *tags*.
- Parte de la arquitectura de [[Docker]]: interactúa con el demonio en el host mediante `pull` y `push`.
- Tiene como instancia pública principal a [[Docker Hub]]: registro oficial y gratuito para imágenes públicas.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=14]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=15]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=22]]

> [!question]- ¿Qué diferencia hay entre un Docker Registry público y uno privado?
> Un registro público (como Docker Hub) permite compartir y descargar imágenes de forma abierta; uno privado restringe el acceso a las imágenes internas de una empresa o equipo.
