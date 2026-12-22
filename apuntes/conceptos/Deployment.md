---
tipo: concepto
aliases: [Deployments]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Deployment

Objeto declarativo de alto nivel en [[Kubernetes]] que administra réplicas de [[Pod|pods]] por medio de [[ReplicaSet|ReplicaSets]]. Proporciona autorreparación (*self-healing*), escalado horizontal, actualizaciones sin tiempo de inactividad (*rolling updates*) e historial para volver a versiones anteriores (*rollbacks*).

## Explicación
El módulo ED2 analiza los Deployments tanto conceptualmente como en laboratorio (por ejemplo, `ping-deploy.yml` en p. 69 y el escalado/actualización de `kubernetes-bootcamp` con `kubectl` en pp. 71, 74 y 83). Al cambiar la imagen o configuración de un Deployment, Kubernetes crea un nuevo ReplicaSet y reemplaza gradualmente los pods antiguos por los nuevos.

## Relaciones
- Gestiona [[ReplicaSet|ReplicaSets]] y [[Pod|pods]]: mantiene el estado deseado y el historial de revisiones.
- Se expone mediante [[Service (Kubernetes)]]: un Service agrupa y balancea tráfico hacia las réplicas creadas por el Deployment.
- Se opera con [[kubectl]]: comandos `scale`, `rollout status`, `rollout history` y `rollout undo`.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=51]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=62]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=67]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=68]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=69]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=70]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=71]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=74]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=83]]

> [!question]- ¿Qué capacidades aporta un Deployment por encima de un Pod o un ReplicaSet aislado?
> Permite realizar *rolling updates* sin caída de servicio, conservar historial de versiones para ejecutar *rollbacks* y escalar horizontalmente de forma declarativa.
