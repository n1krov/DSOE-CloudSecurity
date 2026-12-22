---
tipo: concepto
aliases: [Elastic Kubernetes Service, AWS EKS]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# EKS

Sigla de *Amazon Elastic Kubernetes Service*: servicio gestionado de [[Kubernetes]] en Amazon Web Services (AWS) que simplifica el despliegue, operación y escalado de clústeres en producción.

## Explicación
En la Parte 3 de ED2 se presenta junto a [[GKE]] y [[AKS]] como una de las principales plataformas gestionadas de Kubernetes en la nube pública, y como alternativa más administrada frente a instalar Kubernetes manualmente con [[Kops]]/Heptio sobre instancias EC2. En la diapositiva 110 el material incurre en un error al mencionar «AWS AKS» cuando el servicio de AWS es EKS.

## Relaciones
- Implementación gestionada de [[Kubernetes]]: se encarga del plano de control de la [[Arquitectura de Kubernetes]].
- Convive con [[Kops]] y [[AWS Fargate]]: distintas opciones dentro de AWS para ejecutar contenedores y clústeres.
- Comparable con [[GKE]] y [[AKS]]: equivalentes en Google Cloud y Microsoft Azure.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=46]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=95]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=100]]

> [!question]- ¿Qué servicio gestionado de Kubernetes corresponde a AWS (y con qué error figura en la diapositiva 110)?
> El servicio de AWS es **EKS** (*Elastic Kubernetes Service*); la diapositiva 110 dice erróneamente «AWS AKS» al referirse a **Azure AKS**.
