---
tipo: concepto
aliases: []
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Ingress

Objeto de [[Kubernetes]] mencionado en el temario de ED2 (p. 5) y en la referencia comparativa de exposición de servicios (`NodePort vs LoadBalancer vs Ingress`, p. 59) para gestionar el acceso externo HTTP/HTTPS hacia múltiples [[Service (Kubernetes)|servicios]] dentro del clúster.

## Explicación
El PDF no incluye diapositivas de desarrollo ni manifiestos YAML propios de Ingress, pero lo posiciona junto a `NodePort` y `LoadBalancer` como mecanismo clave de networking y publicación de aplicaciones.

## Relaciones
- Complementa [[Service (Kubernetes)]]: enruta tráfico externo hacia servicios internos según reglas definidas.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=5]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=59]]

> [!question]- ¿En qué contexto menciona ED2 el recurso Ingress?
> Aparece en el temario de Kubernetes (p. 5) y en el artículo comparativo citado junto a `NodePort` y `LoadBalancer` (p. 59).
