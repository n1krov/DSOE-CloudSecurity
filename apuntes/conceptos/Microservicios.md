---
tipo: concepto
aliases: [Arquitectura de microservicios, Arquitectura con microservicios]
materia: [Fundamentos de DevSecOps, Kubernetes y Docker, Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# Microservicios

Arquitectura de backend orientada a aplicaciones grandes y complejas que divide el sistema en pequeños servicios aislados e independientes, definidos según la función de negocio que cumplen. Cada microservicio se comunica con los demás de forma remota (habitualmente por HTTP/JSON) y puede desarrollarse, desplegarse y escalarse por separado.

## Explicación
A diferencia de una [[Arquitectura monolítica]], los microservicios permiten desactivar o modificar un módulo sin afectar necesariamente al resto, asignar recursos de hardware acordes a cada servicio, emplear múltiples lenguajes de programación (p. ej., Java, Python, JS, .NET) y acotar despliegues y depuración. En *Fundamentos de DevSecOps* se mencionan como tendencia en adopción (curva InfoQ), como arquitectura que emplea OAuth para segmentación y defensa en profundidad (*Seguridad por diseño*), y como unidad asignada a un responsable en tickets automáticos de remediación. En *Seguridad en APIs* se destaca su combinación con [[Docker]] y un [[API Gateway]], aunque el diagrama original muestra algunas flechas cruzadas entre servicios y bases de datos vecinas.

## Relaciones
- Contrasta con [[Arquitectura monolítica]]: reemplaza el despliegue único acoplado por servicios independientes y aislados.
- Se expone a través de [[API Gateway]] y [[Backend for Frontend (BFF)]]: centralizan el enrutamiento y adaptan respuestas por tipo de cliente.
- Se comunica mediante [[API]]: expone contratos HTTP/JSON entre servicios y consumidores.
- Se empaqueta habitualmente con [[Docker]] y se orquesta con [[Kubernetes]]: facilita aislamiento, portabilidad y escalado independiente.
- Se relaciona con [[Seguridad por diseño]]: permite aplicar defensa en profundidad y segmentación (por ejemplo con [[OAuth 2.0]]).
- Desafía [[Cloud Security]] y comparte base con [[Entornos efímeros]]: ED5 (pp. 8 y 11) destaca que los microservicios aportan flexibilidad, pero aumentan la complejidad de la seguridad y permiten correr tareas *batch* efímeras en el mismo clúster.

## Fuentes
- [[2.- De arquitectura monolítica a microservicios.pdf#page=3]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=8]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=9]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=10]]
- [[2.- De arquitectura monolítica a microservicios.pdf#page=14]]
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=6]]
- [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=12]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=22]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=8]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=11]]

> [!question]- ¿Qué ventajas operativas ofrecen los microservicios frente a un monolito?
> Permiten desplegar cambios acotados a un servicio, usar distintos lenguajes según necesidad, aislar fallas para evitar caídas totales y escalar de forma independiente solo los módulos que requieren más recursos.
