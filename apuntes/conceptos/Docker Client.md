---
tipo: concepto
aliases: [Docker CLI, Cliente Docker]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Docker Client

Interfaz de línea de comandos (`docker`) con la que el usuario interactúa para enviar instrucciones al [[Docker Engine]]. Incluye comandos principales como `docker build`, `docker pull`, `docker run`, `docker ps`, `docker logs`, `docker stop` y `docker rm`.

## Explicación
Dentro de la arquitectura cliente-servidor de [[Docker]], el cliente no ejecuta los contenedores por sí mismo: traduce cada comando en peticiones hacia el demonio de Docker (`DOCKER_HOST`), el cual puede estar en la misma máquina o en un host remoto.

## Relaciones
- Forma parte de [[Docker]]: es la puerta de entrada operativa para desarrolladores y administradores.
- Se comunica con [[Docker Engine]]: le solicita construir imágenes, descargarlas o gestionar contenedores.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=2]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=14]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=19]]

> [!question]- ¿El Docker Client ejecuta los contenedores directamente?
> No. Envía las instrucciones (`build`, `pull`, `run`, etc.) al [[Docker Engine]], que es quien administra las imágenes y los contenedores.
