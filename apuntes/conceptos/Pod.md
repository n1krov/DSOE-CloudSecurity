---
tipo: concepto
aliases: [Pods]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Pod

Unidad mínima lógica de ejecución y despliegue en [[Kubernetes]]. Encapsula uno o más [[Contenedor|contenedores]] co-localizados (por ejemplo, un contenedor principal junto a un *sidecar*) que comparten el mismo *namespace* de red, dirección IP, `localhost` y volúmenes de almacenamiento.

## Explicación
Los pods son **efímeros** y no durables: si un nodo cae o se escala la aplicación, los pods se destruyen y se crean nuevos con distintas direcciones IP. Por esta razón, en producción rara vez se crean de forma aislada; en su lugar se administran con controladores como [[Deployment]] o [[StatefulSet]], se exponen con [[Service (Kubernetes)|servicios]] de IP estable y desacoplan sus datos con [[Volumes (Kubernetes)|volúmenes]].

## Relaciones
- Encapsula [[Contenedor|contenedores]]: agrupa uno o varios contenedores que cooperan estrechamente.
- Gestionado por [[ReplicationController]], [[ReplicaSet]], [[Deployment]] y [[StatefulSet]]: garantizan réplicas, autorreparación y actualizaciones.
- Expuesto por [[Service (Kubernetes)]]: seleccionado mediante [[Labels y Selectors]] para ofrecer acceso estable.
- Desacopla datos con [[Volumes (Kubernetes)]] y [[PersistentVolumeClaim]]: preserva información más allá del ciclo de vida efímero del pod.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=50]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=51]]

> [!question]- ¿Qué recursos comparten dos contenedores que corren dentro del mismo Pod?
> Comparten la misma dirección IP y *namespace* de red (se comunican por `localhost`), además de poder montar los mismos volúmenes definidos en el pod.
