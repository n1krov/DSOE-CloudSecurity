---
tipo: concepto
aliases: [Fargate]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# AWS Fargate

Servicio *serverless* de Amazon Web Services que permite ejecutar [[Contenedor|contenedores]] sin tener que aprovisionar ni pagar directamente por servidores o nodos subyacentes.

## Explicación
En la diapositiva 97 de ED2 se presenta dentro de las opciones de ejecución de contenedores y [[Kubernetes]] en AWS, indicando que en el momento en que se elaboró la presentación aún figuraba como «no disponible» en la región/servicio referido.

> [!note] Agregado por el agente
> La anotación «no disponible» responde a la antigüedad de la presentación (alrededor de 2018); actualmente AWS Fargate está disponible de forma general y se integra con [[EKS]] y ECS.

## Relaciones
- Ejecuta [[Contenedor|contenedores]] en la nube de AWS: convive con [[EKS]] y [[Kops]] dentro del ecosistema de [[Kubernetes]] en AWS.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=97]]

> [!question]- ¿Qué ventaja principal propone AWS Fargate al ejecutar contenedores?
> Evitar administrar y pagar directamente por la infraestructura de nodos virtuales donde corren los contenedores.
