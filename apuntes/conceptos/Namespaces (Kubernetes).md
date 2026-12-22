---
tipo: concepto
aliases: [Namespaces, Namespace]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Namespaces (Kubernetes)

Divisiones lógicas dentro de un mismo clúster de [[Kubernetes]] que permiten aislar y organizar recursos entre equipos, proyectos o entornos. En las salidas de `kubectl` y [[Minikube]] mostradas en ED2 aparecen los espacios predeterminados `default`, `kube-public` y `kube-system`.

## Explicación
Ayudan a evitar colisiones de nombres y a estructurar la administración de objetos en clústeres compartidos. El temario de laboratorios de la diapositiva 3 incluye un ejercicio específico de *Namespaces & Context*.

## Relaciones
- Organiza objetos de [[Kubernetes]]: agrupa [[Pod|pods]], [[Deployment|deployments]] y [[Service (Kubernetes)|servicios]] en ámbitos separados.
- Se consulta mediante [[kubectl]]: permite filtrar o alternar contexto entre *namespaces*.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=3]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=94]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=99]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=102]]

> [!question]- ¿Qué tres namespaces predeterminados aparecen en las capturas de clúster de ED2?
> `default`, `kube-public` y `kube-system`.
