---
tipo: concepto
aliases: [Replication Controller, RC]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# ReplicationController

Controlador clásico de [[Kubernetes]] que garantiza que un número específico de réplicas de un [[Pod]] se mantenga en ejecución en todo momento, creando nuevos pods si alguno falla o se elimina (*self-healing*).

## Explicación
En la diapositiva 52 de ED2 se ilustra cómo un `ReplicationController` vigila las réplicas deseadas dentro del clúster y reemplaza automáticamente las instancias caídas. En flujos modernos, su función es reemplazada por [[ReplicaSet]] gestionado a través de un [[Deployment]]. (En la slide 52 figura con la errata «ReplicationControllerse».)

## Relaciones
- Administra [[Pod|pods]]: asegura la cantidad deseada de instancias activas.
- Antecesor de [[ReplicaSet]]: cumple el mismo propósito base de replicación y autorreparación.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=42]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=48]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=52]]

> [!question]- ¿Qué mecanismo aplica un ReplicationController cuando muere uno de los pods que supervisa?
> Autorreparación (*self-healing*): detecta que hay menos réplicas activas que las deseadas y crea un nuevo pod para restablecer el conteo.
