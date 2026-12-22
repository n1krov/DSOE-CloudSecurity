---
tipo: concepto
aliases: [SC, Storage Classes]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# StorageClass

Objeto de [[Kubernetes]] que define clases o perfiles de almacenamiento (proveedor, rendimiento, tipo de disco) y habilita el aprovisionamiento dinámico de [[PersistentVolume|PersistentVolumes]] cuando se crea un [[PersistentVolumeClaim]].

## Explicación
En la diapositiva 79 de ED2 se distingue el flujo dinámico (`pod → pvc → sc`) frente al estático (`pod → pvc → pv`). Gracias a las *StorageClasses*, los desarrolladores solicitan almacenamiento mediante un PVC sin necesitar que un administrador cree cada volumen físico manualmente.

## Relaciones
- Aprovisiona [[PersistentVolume]]: genera volúmenes automáticamente bajo demanda.
- Referenciada por [[PersistentVolumeClaim]]: mediante el campo `storageClassName`.
- Parte del subsistema [[Container Storage Interface (CSI)]]: se articula con plugins externos de almacenamiento.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=77]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=79]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=82]]

> [!question]- ¿Qué ventaja aporta una StorageClass en un clúster con múltiples equipos?
> Permite ofrecer perfiles de almacenamiento estandarizados que aprovisionan PVs de forma automática cada vez que un equipo crea un PVC.
