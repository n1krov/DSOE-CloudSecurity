---
tipo: concepto
aliases: [Gobernanza Riesgo y Cumplimiento, Governance Risk and Compliance]
materia: [Fundamentos de DevSecOps, Cloud Security Fundamentals]
estado: por-repasar
---
# GRC

Sigla de *Governance, Risk and Compliance* (Gobernanza, Riesgo y Cumplimiento): estrategia organizacional que unifica bajo una misma metodología la alineación de la tecnología con los objetivos de negocio, la gestión de riesgos y el cumplimiento de leyes, estándares y regulaciones.

## Explicación
La Clase 6 de *Fundamentos de DevSecOps* advierte que mantener GRC basado en hojas de Excel, tickets manuales y aprobaciones tardías crea «muros de cumplimiento» incompatibles con la velocidad de DevOps. Además, el incumplimiento acarrea sanciones económicas y reputacionales (el material cita la multa de USD 100.000 aplicada por CFPB a Dwolla). En organizaciones maduras, GRC se automatiza mediante código y trazabilidad continua dentro del *pipeline*.

## Relaciones
- Se apoya en [[Gestión de riesgos ágil]] y [[ROSI]]: sustenta la dimensión de riesgo y la priorización económica de controles.
- Se operacionaliza mediante [[Policy as Code]], [[Compliance as Code]] y [[Seguridad como código]]: reemplaza revisiones manuales lentas por validaciones continuas.
- Se integra en [[DevSecOps]]: alinea gobernanza y auditoría con la entrega rápida de software.
- Se refleja en [[Gestión Cloud]], [[Cloud Compliance]] y [[Cloud Security]]: en ED5 (pp. 24, 37–38 y 49) el gobierno, el cumplimiento y la gestión de riesgos forman parte del roadmap para reducir la superficie de ataque en la nube.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=4]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=5]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=6]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=7]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=8]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=9]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=10]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=24]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=37]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=38]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=49]]

> [!question]- ¿Qué problema surge cuando GRC se gestiona de forma manual en un entorno DevOps?
> Aparece el llamado «muro de cumplimiento»: las hojas de cálculo, tickets y revisiones manuales no escalan al ritmo de los despliegues frecuentes, frenan la liberación o dejan riesgos sin controlar.
