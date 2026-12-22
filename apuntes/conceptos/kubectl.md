---
tipo: concepto
aliases: [Kubernetes CLI]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# kubectl

Herramienta oficial de línea de comandos de [[Kubernetes]] (escrita en Go) que actúa como cliente HTTP/REST del API Server del clúster. Permite crear, consultar, escalar, actualizar y eliminar objetos tanto de forma imperativa como mediante manifiestos YAML declarativos.

## Explicación
El módulo ED2 dedica las diapositivas 83–84 y 88 a explicar su funcionamiento y recopilar comandos esenciales (`kubectl get`, `describe`, `create`/`apply`, `expose`, `scale`, `rollout status/history/undo`, `logs`, `exec`, `delete`). En cada operación, `kubectl` envía peticiones autenticadas y autorizadas al API Server ubicado en el *master node*.

## Relaciones
- Opera [[Kubernetes]]: interfaz principal del administrador y desarrollador hacia el clúster.
- Interactúa con la [[Arquitectura de Kubernetes]]: consume el API Server REST del plano de control.
- Gestiona [[Pod|pods]], [[Deployment|deployments]], [[Service (Kubernetes)|servicios]], [[Namespaces (Kubernetes)|namespaces]] y [[PersistentVolumeClaim|PVCs]].

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=4]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=42]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=48]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=83]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=84]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=88]]

> [!question]- ¿Con qué componente del clúster se comunica directamente `kubectl`?
> Con el API Server (interfaz REST HTTP) del nodo *master*; nunca accede de forma directa a `etcd` ni a los *worker nodes*.
