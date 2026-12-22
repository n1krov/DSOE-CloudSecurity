---
tipo: concepto
aliases: []
materia: [Kubernetes y Docker]
estado: por-repasar
---
# etcd

Almacén clave-valor distribuido, consistente y de alta disponibilidad utilizado por [[Kubernetes]] para persistir todo el estado y configuración del clúster. Emplea el algoritmo de consenso RAFT para coordinar múltiples réplicas.

## Explicación
Según las diapositivas 48 y 49 de ED2, `etcd` debe desplegarse en un número impar de instancias (por ejemplo, 3 o 5) para poder elegir un líder y mantener quórum mediante RAFT ante fallos de un nodo. Dentro de la [[Arquitectura de Kubernetes]], es la fuente única de verdad consultada y actualizada a través del API Server.

## Relaciones
- Componente central de [[Arquitectura de Kubernetes]]: reside en el plano de control (*master*) y almacena el estado global del clúster.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=42]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=43]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=48]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=49]]

> [!question]- ¿Por qué se recomienda desplegar `etcd` con un número impar de nodos?
> Porque utiliza el protocolo de consenso RAFT, que requiere una mayoría (quórum) para tomar decisiones y evitar particiones divididas (*split-brain*).
