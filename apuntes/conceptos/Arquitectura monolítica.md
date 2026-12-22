---
tipo: concepto
aliases: [Monolito, Arquitecturas monolíticas]
materia: [Kubernetes y Docker, Seguridad en APIs]
estado: por-repasar
---
# Arquitectura monolítica

Estilo de arquitectura de software en el que todos los módulos de una aplicación (por ejemplo, compras, ventas y clientes) se desarrollan y despliegan en una única base de código y comparten el mismo hardware y base de datos. Las llamadas entre módulos se realizan de forma local dentro del mismo proceso.

## Explicación
Resulta fácil de construir en las etapas iniciales de un proyecto, pero se vuelve difícil de mantener y evolucionar a medida que la aplicación crece: cualquier cambio obliga a redesplegar toda la aplicación, la falla de un módulo puede comprometer el sistema completo y el equipo suele quedar atado a una misma tecnología. El material de *Seguridad en APIs* muestra dos variantes: la clásica (servidores web que devuelven HTML tras un balanceador) y una variante más moderna con frontend SPA en CDN (Angular/React/Vue) que consume JSON del monolito.

## Relaciones
- Contrasta con [[Microservicios]]: alternativa que descompone los módulos en servicios independientes y desplegables por separado.
- Puede exponer una [[API]]: en su variante moderna con frontend separado, el monolito entrega datos JSON sin dejar de mantener el backend acoplado.

## Fuentes
- [[2.- De arquitectura monolítica a microservicios.pdf#page=4]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=5]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=6]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=7]]

> [!question]- ¿Cuál es el principal riesgo operativo de una arquitectura monolítica cuando crece?
> Que un fallo en un solo módulo puede afectar a toda la aplicación y cualquier modificación pequeña requiere probar y redesplegar el sistema completo.
