---
tipo: concepto
aliases: [VM, VMs, Virtual Machine, Virtualización tradicional]
materia: [Kubernetes y Docker, Seguridad en APIs]
estado: por-repasar
---
# Máquina Virtual

Entorno computacional virtualizado que emula un sistema completo ejecutándose sobre un hipervisor encima del sistema operativo o hardware anfitrión. Cada máquina virtual incluye su propio sistema operativo invitado (*Guest OS*), además de las librerías y la aplicación que aloja.

## Explicación
Tanto en *Kubernetes y Docker* como en *Seguridad en APIs*, las máquinas virtuales se estudian en comparación con los contenedores (*VM vs Containers*). Al duplicar el sistema operativo invitado por cada aplicación, consumen más recursos y tardan más en iniciarse que un [[Contenedor]], aunque ofrecen un nivel de aislamiento tradicional muy extendido e incluso pueden alojar un [[Docker Engine]] o un nodo local de [[Minikube]] en su interior.

## Relaciones
- Contrasta con [[Contenedor]]: la VM incluye un *Guest OS* completo sobre un hipervisor, mientras que el contenedor comparte el kernel del host.
- Puede alojar [[Docker]] o [[Minikube]]: en entornos de desarrollo (por ejemplo, VirtualBox en Windows/macOS) se usa una VM para correr contenedores o un clúster local.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=10]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=13]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=91]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=12]]

> [!question]- ¿Qué capa adicional lleva una máquina virtual que no está presente en un contenedor?
> Un sistema operativo invitado completo (*Guest OS*) ejecutándose sobre el hipervisor para cada aplicación virtualizada.
