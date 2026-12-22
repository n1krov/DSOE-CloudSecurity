---
tipo: concepto
aliases: [Security as Code, SaC]
materia: [Fundamentos de DevSecOps]
estado: por-repasar
---
# Seguridad como código

Principio que consiste en definir, versionar y automatizar las prácticas, configuraciones y controles de seguridad dentro de un repositorio de código y del *pipeline* de [[DevSecOps]], en lugar de mantenerlos aislados en documentos Word o PDF estáticos.

## Explicación
Según la Clase 6 de *Fundamentos de DevSecOps*, codificar la seguridad desde el inicio de un proyecto en la nube permite compartir criterios claros entre desarrollo, seguridad y operaciones, aplicar controles repetibles en cada cambio y generar evidencia auditable de manera continua.

## Relaciones
- Complementa [[Policy as Code]] y [[Compliance as Code]]: juntos integran controles técnicos, políticas y normativas dentro del flujo automatizado.
- Habilita [[Shift Left]] y [[GRC]]: convierte los requisitos de seguridad en verificaciones tempranas y trazables.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=19]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=20]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=21]]

> [!question]- ¿Por qué la seguridad como código resulta más efectiva que documentar controles en Word o PDF?
> Porque los controles guardados en código se versionan, revisan, prueban y ejecutan automáticamente en cada despliegue, evitando que queden desactualizados o dependan de verificaciones manuales.
