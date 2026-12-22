---
tipo: concepto
aliases: [ReplicaSets, Replica Set]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# ReplicaSet

Controlador de [[Kubernetes]] que asegura que un conjunto replicado de [[Pod|pods]] idénticos permanezca ejecutándose según la versión y el selector declarados. Es el sucesor moderno del [[ReplicationController]] y habitualmente se administra indirectamente mediante un [[Deployment]].

## Explicación
El diagrama de la diapositiva 62 de ED2 muestra la jerarquía `DEPLOYMENT → REPLICA SET (V1 / V2 / V3) → POD → NODE`, donde cada versión desplegada mantiene su propio ReplicaSet para facilitar transiciones controladas y vueltas atrás (*rollbacks*).

## Relaciones
- Controlado por [[Deployment]]: el Deployment crea y escala los ReplicaSets en cada actualización.
- Administra [[Pod|pods]]: garantiza que exista el número deseado de réplicas por versión.
- Sucede a [[ReplicationController]]: reemplaza el controlador clásico con capacidades de selección más flexibles.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=3]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=62]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=99]]

> [!question]- ¿Por qué no suele crearse un ReplicaSet manualmente en producción?
> Porque al gestionarlo a través de un [[Deployment]] se obtienen de forma integrada actualizaciones graduales (*rolling updates*), historial de versiones y *rollbacks* automáticos.
