---
tipo: concepto
aliases: [kops]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Kops

Herramienta *open source* para crear, administrar y actualizar clústeres de [[Kubernetes]] autogestionados en producción sobre infraestructura en la nube, mencionada en ED2 específicamente para despliegues sobre instancias de Amazon Web Services (AWS).

## Explicación
El material de la Parte 3 (p. 98) menciona `kops` (junto a la arquitectura de referencia Heptio) como alternativa para instalar Kubernetes en AWS cuando no se utiliza un servicio gestionado como [[EKS]].

## Relaciones
- Despliega [[Kubernetes]] en AWS: alternativa autogestionada frente a [[EKS]] y [[AWS Fargate]].

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=46]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=98]]

> [!question]- ¿Qué papel cumple `kops` en el despliegue de Kubernetes en AWS?
> Permite aprovisionar y operar clústeres de Kubernetes directamente sobre instancias de AWS de forma automatizada.
