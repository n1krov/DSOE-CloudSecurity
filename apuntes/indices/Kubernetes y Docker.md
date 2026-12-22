---
tipo: indice
materia: Kubernetes y Docker
---
# Mapa de la materia: Kubernetes y Docker

Módulo **ED2** (`ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf`, 111 págs.). Abarca desde los fundamentos de contenedores y Docker hasta la arquitectura, objetos, almacenamiento persistente y operación local y en la nube de Kubernetes. *(Nota: `ED3Hackademy Kubernetes y Docker Fundamentals.pptx.pdf` es un duplicado idéntico de este mismo archivo.)*

## Orden sugerido para estudiar
1. [[ED2 - Parte 1 - Docker y Contenedores]] — Contenedores vs. máquinas virtuales, arquitectura de Docker, imágenes, registros y transición hacia orquestadores.
2. [[ED2 - Parte 2 - Kubernetes Conceptos, Storage y Arquitectura]] — Plano de control y *worker nodes*, `etcd`, Pods, ReplicaSets, Deployments, Services, almacenamiento persistente (CSI, PV, PVC, StorageClass) y `kubectl`.
3. [[ED2 - Parte 3 - Kubernetes Local y en Producción]] — Práctica local con Minikube y despliegue en producción (AWS/EKS/Fargate/Kops, GKE y AKS).

## Conceptos por tema

### Contenedores y arquitectura de Docker
- [[Docker]]
- [[Contenedor]]
- [[Máquina Virtual]]
- [[Imagen de Docker]]
- [[Dockerfile]]
- [[Docker Engine]]
- [[Docker Client]]
- [[Docker Registry]]
- [[Docker Hub]]

### Orquestación y arquitectura de Kubernetes
- [[Orquestador de contenedores]]
- [[Docker Swarm]]
- [[Kubernetes]]
- [[Arquitectura de Kubernetes]]
- [[etcd]]
- [[kubectl]]

### Cargas de trabajo, organización y red
- [[Pod]]
- [[ReplicationController]]
- [[ReplicaSet]]
- [[Deployment]]
- [[StatefulSet]]
- [[Labels y Selectors]]
- [[Service (Kubernetes)]]
- [[Ingress]]
- [[Namespaces (Kubernetes)]]
- [[Secret (Kubernetes)]]

### Almacenamiento persistente
- [[Volumes (Kubernetes)]]
- [[PersistentVolume]]
- [[PersistentVolumeClaim]]
- [[StorageClass]]
- [[Container Storage Interface (CSI)]]

### Entornos locales y en la nube
- [[Minikube]]
- [[Kops]]
- [[AWS Fargate]]
- [[EKS]]
- [[GKE]]
- [[AKS]]

### Conceptos transversales mencionados en el módulo
- [[DevSecOps]]
- [[CI-CD]]
- [[Microservicios]]
- [[Arquitectura monolítica]]

## Apuntes
- [[ED2 - Parte 1 - Docker y Contenedores]]
- [[ED2 - Parte 2 - Kubernetes Conceptos, Storage y Arquitectura]]
- [[ED2 - Parte 3 - Kubernetes Local y en Producción]]
