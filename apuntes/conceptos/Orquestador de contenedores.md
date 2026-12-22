---
tipo: concepto
aliases: [Orquestadores de contenedores, Container orchestrator]
materia: [Kubernetes y Docker]
estado: por-repasar
---
# Orquestador de contenedores

Herramienta o plataforma que automatiza el despliegue, escalado, monitoreo, red, recuperación ante fallos y gestión del ciclo de vida de múltiples [[Contenedor|contenedores]] distribuidos en un clúster de servidores.

## Explicación
Ejecutar contenedores de forma manual con comandos `docker run` funciona para pruebas locales, pero en entornos productivos con decenas o cientos de servicios se vuelve inmanejable. Un orquestador coordina dónde se ejecuta cada contenedor, mantiene el número deseado de réplicas y gestiona el tráfico y la disponibilidad si un nodo falla. El curso enumera como ejemplos principales a [[Kubernetes]], [[Docker Swarm]], Nomad y Apache Mesos.

## Relaciones
- Gestiona [[Contenedor|contenedores]] a escala: automatiza tareas operativas que en un solo host serían manuales.
- Incluye a [[Kubernetes]] y [[Docker Swarm]]: dos de las plataformas mostradas en el módulo.

## Fuentes
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=35]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=36]]
- [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=37]]

> [!question]- ¿Por qué no alcanza con usar Docker en un solo servidor cuando crece una aplicación?
> Porque se necesita coordinar múltiples máquinas, escalar contenedores según la carga, redistribuirlos ante fallos de nodos y automatizar actualizaciones y descubrimiento de servicios.
