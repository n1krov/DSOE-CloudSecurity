---
tipo: concepto
aliases: [StatefulSets]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# StatefulSet

Controlador de [[Kubernetes]] orientado a cargas de trabajo con estado (*stateful*), como bases de datos replicadas, que requieren identidad de red estable, almacenamiento persistente asociado a cada instancia y un orden predecible de despliegue y escalado.

## Explicación
En la diapositiva 80 de ED2 se menciona junto al esquema de volúmenes y desacoplamiento del almacenamiento respecto al ciclo de vida efímero del [[Pod]]. A diferencia de un [[Deployment]] pensado para aplicaciones intercambiables sin estado, cada pod de un `StatefulSet` mantiene su propio almacenamiento y nombre predecible.

## Relaciones
- Administra [[Pod|pods]] con estado: ofrece identidad y persistencia estable por réplica.
- Utiliza [[PersistentVolumeClaim]] y [[Volumes (Kubernetes)]]: conserva los datos de cada instancia ante reinicios.
- Contrasta con [[Deployment]]: orientado a cargas *stateful* frente a cargas *stateless*.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=80]]

> [!question]- ¿Qué tipo de aplicaciones se benefician de un StatefulSet frente a un Deployment?
> Aplicaciones con estado (por ejemplo, bases de datos en clúster) que necesitan identidad de red persistente, almacenamiento propio estable por réplica y orden garantizado al iniciar o escalar.
