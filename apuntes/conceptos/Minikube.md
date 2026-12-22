---
tipo: concepto
aliases: []
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Minikube

Herramienta que ejecuta una versión local y simplificada de [[Kubernetes]] de un solo nodo dentro de una [[Máquina Virtual]] (habitualmente VirtualBox), pensada para aprendizaje, desarrollo y pruebas en Linux, Windows y macOS.

## Explicación
Como muestra la comparativa de la diapositiva 45 de ED2, Minikube concentra en una sola máquina los roles de *master* y *worker*. El módulo presenta sus requisitos (Docker, VirtualBox, `kubectl` y Minikube) y comandos básicos como `minikube start`, `minikube ssh`, `minikube dashboard`, `minikube stop` y `minikube delete` (pp. 89–94).

## Relaciones
- Implementa [[Kubernetes]] en local: facilita practicar sin necesidad de un clúster en la nube.
- Se apoya en [[Máquina Virtual]]: ejecuta el nodo único sobre un hipervisor local como VirtualBox.
- Se opera con [[kubectl]]: permite desplegar pods, deployments y servicios de prueba.
- Contrasta con [[EKS]], [[GKE]] y [[AKS]]: pensado para desarrollo local frente a clústeres multi-nodo gestionados en producción.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=45]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=46]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=89]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=90]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=91]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=92]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=93]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=94]]

> [!question]- ¿Qué diferencia arquitectónica tiene Minikube frente a un clúster multi-nodo de producción?
> Minikube corre un único nodo local (virtualizado) donde conviven el plano de control y el nodo de trabajo, por lo que no ofrece la alta disponibilidad ni escala de un clúster distribuido.
