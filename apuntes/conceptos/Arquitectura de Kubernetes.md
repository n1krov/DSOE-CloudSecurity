---
tipo: concepto
aliases: [Componentes de Kubernetes, Master y Worker nodes]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Arquitectura de Kubernetes

Organización distribuida de un clúster de [[Kubernetes]] en dos tipos principales de nodos: el plano de control (*master nodes*), que coordina el estado global, y los nodos de trabajo (*worker nodes*), donde se ejecutan los [[Pod|pods]] con las aplicaciones.

## Explicación
- **Master node (plano de control):** incluye el **API Server** (interfaz REST consumida por [[kubectl]] y los demás componentes), **[[etcd]]** (almacén clave-valor distribuido con consenso RAFT), el **Scheduler** (decide en qué nodo programar cada pod) y el **Controller Manager** (mantiene el estado real alineado con el deseado).
- **Worker node (nodo de trabajo):** aloja el **kubelet** (agente que comunica con el master y gestiona los pods locales), **kube-proxy** (mantiene reglas de red/`iptables` para implementar [[Service (Kubernetes)|servicios]]) y el runtime de contenedores (por ejemplo, [[Docker]]).

En entornos locales como [[Minikube]], master y worker conviven en un único nodo.

## Relaciones
- Estructura interna de [[Kubernetes]]: define cómo colaboran sus componentes de control y cómputo.
- Incluye [[etcd]] y [[kubectl]]: `etcd` persiste el estado y `kubectl` consulta/modifica el estado vía API Server.
- Aloja [[Pod|pods]] y soporta [[Service (Kubernetes)|servicios]]: `kubelet` supervisa los pods y `kube-proxy` dirige el tráfico de red.
- Se despliega en [[Minikube]], [[EKS]], [[GKE]] y [[AKS]]: en los servicios gestionados en la nube, el proveedor administra el plano de control.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=42]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=43]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=44]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=45]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=48]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=87]]

> [!question]- ¿Qué componente del *worker node* traduce los Services de Kubernetes en reglas de red locales como `iptables`?
> `kube-proxy`, que gestiona el enrutamiento del tráfico entrante e interno hacia los pods correspondientes.
