---
tipo: concepto
aliases: [CSI]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Container Storage Interface (CSI)

Interfaz estándar basada en *plugins* que desacopla los proveedores externos de almacenamiento del núcleo de [[Kubernetes]], conectándolos con el subsistema de volúmenes persistentes (`PV`, `PVC`, `SC`).

## Explicación
El diagrama de la diapositiva 77 de ED2 muestra cómo CSI actúa como puente estandarizado para que soluciones de almacenamiento de terceros (en la nube o *on-premise*, como Portworx o StorageOS en p. 79) puedan exponer volúmenes persistentes a Kubernetes sin modificar el código base del orquestador.

## Relaciones
- Conecta storage externo con [[PersistentVolume]], [[PersistentVolumeClaim]] y [[StorageClass]]: habilita la interoperabilidad entre proveedores y el subsistema de almacenamiento de [[Kubernetes]].

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=77]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=79]]

> [!question]- ¿Por qué CSI representa una ventaja para el ecosistema de Kubernetes?
> Porque estandariza la integración de almacenamiento mediante plugins externos, evitando acoplar los controladores de cada fabricante al núcleo de Kubernetes.
