---
tipo: concepto
aliases: [Docker Platform]
materia: [Fundamentos de DevSecOps, Kubernetes y Docker, Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# Docker

Plataforma de software líder para crear, probar, empaquetar y ejecutar aplicaciones en unidades estandarizadas llamadas contenedores. Nació en Linux y actualmente cuenta con soporte y herramientas para trabajar también en Windows y macOS.

## Explicación
Docker resuelve problemas clásicos de portabilidad («en mi máquina funciona») al empaquetar una aplicación con sus binarios y librerías en una [[Imagen de Docker]] que luego se ejecuta como un [[Contenedor]] sobre el [[Docker Engine]]. Su arquitectura básica combina un [[Docker Client]] (CLI con comandos como `build`, `pull` y `run`), un host con el demonio de Docker (imágenes y contenedores locales) y un [[Docker Registry]] remoto (como [[Docker Hub]]). En *Fundamentos de DevSecOps* aparece como hito clave en la línea de tiempo histórica hacia [[DevSecOps]] (alrededor de 2013), y en *Seguridad en APIs* se destaca su uso para empaquetar [[Microservicios]] y un [[API Gateway]].

## Relaciones
- Ejecuta [[Contenedor|contenedores]]: son las instancias aisladas en tiempo de ejecución de una aplicación.
- Utiliza [[Imagen de Docker]] y [[Dockerfile]]: define y empaqueta de forma reproducible las dependencias de la aplicación.
- Se compone de [[Docker Client]], [[Docker Engine]] y [[Docker Registry]]: separan la línea de comandos, el motor de ejecución y la distribución de imágenes.
- Se compara con [[Máquina Virtual]]: evita incluir un sistema operativo invitado completo por aplicación.
- Se integra con [[Microservicios]] y [[Kubernetes]]: aporta el empaquetado que luego orquesta un clúster.
- Habilita [[Entornos efímeros]]: en ED5 (p. 12) se lo destaca junto a [[Kubernetes]] como estándar para crear entornos de desarrollo efímeros similares a producción.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=8]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=14]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=11]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=13]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=14]]
- [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=6]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=12]]

> [!question]- ¿Qué tres componentes principales integran la arquitectura de Docker?
> El cliente Docker (`Docker Client` / CLI), el host con el demonio y recursos locales (`Docker Engine`, imágenes y contenedores) y el registro remoto de imágenes (`Docker Registry`, como Docker Hub).
