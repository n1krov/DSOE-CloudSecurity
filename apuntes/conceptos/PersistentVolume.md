---
tipo: concepto
aliases: [PV]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# PersistentVolume

Recurso de almacenamiento persistente provisionado en un clúster de [[Kubernetes]] (por ejemplo, `GCEPersistentDisk`, NFS o discos de AWS) cuyo ciclo de vida es independiente del ciclo de vida de cualquier [[Pod]] individual.

## Explicación
En el modelo estático mostrado en la diapositiva 79 de ED2, el administrador crea previamente el `PV` y el usuario lo solicita mediante un [[PersistentVolumeClaim]]. En el modelo dinámico, un controlador detecta un nuevo `PVC` y crea automáticamente el `PV` respaldado por una [[StorageClass]].

## Relaciones
- Solicitado por [[PersistentVolumeClaim]]: se vincula (*Bound*) a un PVC compatible.
- Aprovisionado dinámicamente por [[StorageClass]]: permite crear volúmenes bajo demanda sin intervención manual.
- Integrado mediante [[Container Storage Interface (CSI)]]: conecta el subsistema de PV con almacenamiento externo.
- Parte de [[Volumes (Kubernetes)]]: materializa persistencia independiente del pod.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=5]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=77]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=79]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=82]]

> [!question]- ¿En qué se diferencia el aprovisionamiento estático del dinámico en PersistentVolumes?
> En el estático el administrador pre-crea el PV para que un PVC se enlace a él; en el dinámico una [[StorageClass]] crea el PV automáticamente al detectar un nuevo PVC.
