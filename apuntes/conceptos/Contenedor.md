---
tipo: concepto
aliases: [Contenedores, Container, Containers, Contenedor Docker]
materia: [Fundamentos de DevSecOps, Kubernetes y Docker, Seguridad en APIs]
estado: por-repasar
---
# Contenedor

Unidad estándar y portable de software que empaqueta una aplicación junto con sus binarios, librerías y dependencias, ejecutándose de forma aislada sobre el kernel del sistema operativo anfitrión. En el ecosistema [[Docker]], representa una instancia en ejecución creada a partir de una [[Imagen de Docker]].

## Explicación
A diferencia de una [[Máquina Virtual]], un contenedor no incluye un sistema operativo invitado completo, lo que lo hace más ligero, rápido de iniciar y eficiente en el uso de recursos del host. Las escrituras realizadas dentro de un contenedor no modifican la imagen base inmutable desde la que fue lanzado. En *Fundamentos de DevSecOps*, la tabla de [[Seguridad por diseño]] remarca la importancia de fortalecer la seguridad de los contenedores en tiempo de ejecución y mediante políticas.

## Relaciones
- Instanciado a partir de [[Imagen de Docker]]: la imagen aporta la plantilla inmutable que el contenedor ejecuta.
- Gestionado por [[Docker]] y [[Docker Engine]]: se crea, arranca, inspecciona y elimina mediante el motor de contenedores.
- Contrasta con [[Máquina Virtual]]: comparte el kernel del host en vez de virtualizar un SO invitado completo por app.
- Se agrupa en [[Pod]]: en [[Kubernetes]], uno o más contenedores comparten red y volúmenes dentro de un pod.
- Requiere controles en [[Seguridad por diseño]]: debe endurecerse en tiempo de ejecución y regirse por políticas.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=7]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=10]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=11]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=17]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=11]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=12]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=13]]
- [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=12]]

> [!question]- ¿Por qué un contenedor suele ser más ligero que una máquina virtual?
> Porque comparte el kernel del sistema operativo del host y solo empaqueta la aplicación con sus binarios y librerías, en lugar de levantar un sistema operativo invitado completo para cada instancia.
