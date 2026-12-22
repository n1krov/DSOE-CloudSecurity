---
tipo: concepto
aliases: [Docker daemon]
materia: [Kubernetes y Docker, Seguridad en APIs]
estado: por-repasar
---
# Docker Engine

Motor o demonio de [[Docker]] que se ejecuta en el host y se encarga de construir imágenes, descargarlas de registros y crear, ejecutar y administrar [[Contenedor|contenedores]]. Expone sus capacidades mediante una API REST que consume la interfaz de línea de comandos (`Docker Client`).

## Explicación
En las comparativas *VM vs Containers* tanto de ED2 como de ED4, el Docker Engine aparece como la capa ubicada sobre el sistema operativo anfitrión que reemplaza al hipervisor y permite que múltiples contenedores compartan el mismo kernel sin levantar un sistema operativo invitado por cada aplicación.

## Relaciones
- Forma parte de [[Docker]]: constituye el componente servidor (`DOCKER_HOST`) que gestiona imágenes y contenedores locales.
- Recibe órdenes de [[Docker Client]]: la CLI `docker` envía comandos al demonio vía API.
- Ejecuta [[Contenedor|contenedores]] a partir de [[Imagen de Docker]]: administra su ciclo de vida sobre el SO del host.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=10]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=14]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=18]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=12]]

> [!question]- ¿Qué papel cumple el Docker Engine en comparación con un hipervisor tradicional?
> Corre sobre el sistema operativo del host y permite ejecutar contenedores aislados compartiendo el kernel anfitrión, sin requerir un sistema operativo invitado completo para cada aplicación.
