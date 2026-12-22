---
tipo: concepto
aliases: [PVC]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# PersistentVolumeClaim

Solicitud de almacenamiento persistente declarada por un usuario o aplicación en [[Kubernetes]], donde se especifica la capacidad requerida (por ejemplo, `10Gi`), el modo de acceso (como `ReadWriteOnce`) y, opcionalmente, el `storageClassName`.

## Explicación
Como ilustra el bucle de control de la diapositiva 82 (*PV Subsystem Control Loop*), cuando se crea un nuevo PVC en el API Server, Kubernetes busca un [[PersistentVolume]] existente compatible o solicita a la [[StorageClass]] que cree uno dinámicamente antes de vincularlo (*Bound*) al [[Pod]] consumidor.

## Relaciones
- Consume un [[PersistentVolume]]: abstrae los detalles físicos del almacenamiento subyacente.
- Activa [[StorageClass]]: dispara la creación automática de un PV en aprovisionamiento dinámico.
- Montado por [[Pod]] y [[StatefulSet]]: provee almacenamiento persistente desacoplado.
- Integrado vía [[Container Storage Interface (CSI)]]: parte del subsistema estándar de almacenamiento.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=60]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=77]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=79]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=82]]

> [!question]- ¿Qué datos clave suele declarar un manifiesto PVC como el visto en ED2?
> El tamaño de almacenamiento solicitado, los modos de acceso (por ejemplo `ReadWriteOnce`) y el nombre de la `StorageClass` que atenderá la solicitud.
