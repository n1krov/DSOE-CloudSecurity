---
tipo: concepto
aliases: [Volúmenes, Volumes]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Volumes (Kubernetes)

Abstracción de almacenamiento de [[Kubernetes]] que permite desacoplar los datos del ciclo de vida efímero de los [[Contenedor|contenedores]] y [[Pod|pods]]. Los contenedores dentro de un pod pueden montar el mismo volumen para compartir archivos o persistir estado más allá de un reinicio.

## Explicación
Como resume el diagrama de la diapositiva 80 (*Kubernetes Volumes — All about decoupling storage from Pods*), el almacenamiento persistente se gestiona como un recurso independiente mediante el subsistema de [[PersistentVolume]], [[PersistentVolumeClaim]], [[StorageClass]] y [[Container Storage Interface (CSI)]].

## Relaciones
- Desacopla datos de [[Pod]]: evita perder información cuando un pod se destruye o reprograma.
- Se implementa a escala de clúster con [[PersistentVolume]], [[PersistentVolumeClaim]] y [[StorageClass]].
- Soportado por [[StatefulSet]]: mantiene datos estables por réplica en cargas con estado.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=5]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=50]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=80]]

> [!question]- ¿Qué problema fundamental resuelven los Volumes en Kubernetes?
> Evitan que los datos de la aplicación se pierdan cuando un contenedor o un pod efímero se reinicia, falla o es reprogramado en otro nodo.
