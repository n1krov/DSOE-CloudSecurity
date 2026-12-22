---
tipo: concepto
aliases: [K8s, k8s]
materia: [Kubernetes y Docker, Cloud Security Fundamentals]
estado: por-repasar
---
# Kubernetes

Plataforma *open source* de orquestación de contenedores originada por Google (como evolución de su sistema interno Borg) y actualmente albergada por la Cloud Native Computing Foundation (CNCF). Permite desplegar, escalar y gestionar aplicaciones en contenedores sobre un clúster de forma declarativa y multi-nube.

## Explicación
Kubernetes automatiza tareas operativas complejas como planificación de cargas en nodos, reinicio automático (*self-healing*), escalado horizontal, descubrimiento de servicios, balanceo de carga, actualizaciones sin caída (*rolling updates*) y gestión de almacenamiento persistente. Puede ejecutarse localmente (con [[Minikube]]), en infraestructura propia (*bare metal*) o mediante servicios gestionados en la nube pública.

## Relaciones
- Es un [[Orquestador de contenedores]]: automatiza la operación de contenedores a escala de clúster.
- Sigue la [[Arquitectura de Kubernetes]]: separa el plano de control (*master*) de los nodos de trabajo (*worker*).
- Se opera mediante [[kubectl]]: envía definiciones declarativas (habitualmente YAML) a la API REST del clúster.
- Despliega [[Pod|pods]], [[Deployment|deployments]], [[Service (Kubernetes)|servicios]] y [[Volumes (Kubernetes)|volúmenes]].
- Se ofrece localmente en [[Minikube]] y gestionado en [[EKS]], [[GKE]] y [[AKS]].
- Habilita [[Entornos efímeros]]: en ED5 (p. 12) se lo presenta junto a [[Docker]] como estándar para ejecutar apps cloud y levantar entornos de desarrollo efímeros en segundos.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=38]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=40]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=41]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=12]]

> [!question]- ¿Qué significa que Kubernetes trabaje de forma declarativa?
> Que el operador define el estado deseado del sistema (por ejemplo, cantidad de réplicas o almacenamiento en archivos YAML) y los controladores del clúster actúan continuamente para mantener el estado real alineado con ese objetivo.
