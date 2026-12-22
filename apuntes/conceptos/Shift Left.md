---
tipo: concepto
aliases: [Despliegue hacia la izquierda, Desplazamiento hacia la izquierda]
materia: [Fundamentos de DevSecOps]
estado: por-repasar
---
# Shift Left

Enfoque de ingeniería y seguridad que traslada las pruebas, validaciones y controles de cumplimiento hacia las etapas más tempranas del ciclo de desarrollo (diseño, codificación, *check-in* y *build*). Su meta es descubrir y remediar vulnerabilidades antes de que el software llegue a producción.

## Explicación
Cuando la seguridad se trata como un paso tardío previo a la liberación, los hallazgos resultan más costosos de corregir y generan retrasos («muros de cumplimiento»). Al aplicar *Shift Left*, los requisitos se codifican y se verifican automáticamente cada vez que cambia el código de la aplicación o la infraestructura. La Clase 6 de *Fundamentos de DevSecOps* presenta un esquema de cinco prácticas para aplicar *Shift Left* al cumplimiento en la nube (desarrollando en detalle tres de ellas en el PDF).

## Relaciones
- Materializado mediante [[AST (Application Security Testing)]]: automatiza pruebas de seguridad desde el repositorio y el *pipeline*.
- Materializado mediante [[Compliance as Code]], [[Policy as Code]] y [[Seguridad como código]]: convierte requisitos normativos y controles en código ejecutable temprano.
- Alineado con [[The Three Ways]]: responde a la Segunda Forma al entregar retroalimentación inmediata al equipo de desarrollo.
- Complementa [[Seguridad por diseño]]: refuerza la prevención temprana desde la concepción del sistema.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=18]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=19]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=20]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=21]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=22]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=23]]

> [!question]- ¿Qué problema resuelve Shift Left respecto a la auditoría tradicional previa a producción?
> Reduce costos y demoras al detectar defectos de seguridad y cumplimiento durante el desarrollo y la verificación de código, en lugar de descubrirlos cuando la liberación ya está lista para desplegarse.
