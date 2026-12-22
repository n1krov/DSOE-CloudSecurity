---
tipo: concepto
aliases: [Google Kubernetes Engine]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# GKE

Sigla de *Google Kubernetes Engine*: servicio gestionado de [[Kubernetes]] en Google Cloud Platform (GCP) que administra clústeres multi-nodo integrados de forma nativa con los servicios de la nube de Google.

## Explicación
La Parte 3 de ED2 (pp. 103–107) describe que GKE opera mediante *Clusters* donde un *Cluster Master* gestionado planifica [[Pod|pods]] sobre los nodos de trabajo. En el espectro de gestión de GCP ilustrado en la diapositiva 104, GKE se sitúa en un punto intermedio entre *App Engine* (más administrado) y *Compute Engine* (más control sobre infraestructura).

## Relaciones
- Implementación gestionada de [[Kubernetes]]: abstrae la operación del plano de control definido en la [[Arquitectura de Kubernetes]].
- Comparable con [[EKS]] y [[AKS]]: sus equivalentes en AWS y Azure.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=46]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=95]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=100]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=102]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=103]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=104]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=106]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=107]]

> [!question]- ¿Dónde se ubica GKE dentro de la escala de servicios de cómputo de GCP mostrada en ED2?
> En el punto intermedio entre *App Engine* (mayor abstracción y gestión) y *Compute Engine* (máximo control sobre máquinas virtuales).
