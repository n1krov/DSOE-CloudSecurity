---
tipo: concepto
aliases: [Cumplimiento como código, CaC]
materia: [Fundamentos de DevSecOps]
estado: por-repasar
---
# Compliance as Code

Enfoque que automatiza y verifica de forma continua los requisitos normativos y regulatorios (como CIS, DISA, PCI-DSS, SOC o GDPR) expresándolos como código ejecutable dentro del *pipeline* [[CI-CD]]. Permite aplicar [[Shift Left]] al cumplimiento para detectar desvíos antes de llegar a producción.

## Explicación
En lugar de esperar a una auditoría manual final con listas de verificación en papel o tickets, *Compliance as Code* codifica los controles desde el inicio del proyecto, los guarda en un repositorio versionado, prueba los cambios en el código de aplicación y valida también los artefactos de [[Infraestructura como código]]. La Clase 6 presenta un diagrama de cinco prácticas de AWS para lograr *shift-left* de seguridad y cumplimiento (desarrollando en detalle tres de ellas).

## Relaciones
- Aplica [[Shift Left]] sobre [[GRC]]: adelanta la verificación de normas al desarrollo y las pruebas.
- Se apoya en [[Policy as Code]] y [[Seguridad como código]]: utiliza reglas automatizadas y versionadas para comprobar cumplimiento.
- Valida [[Infraestructura como código]]: inspecciona plantillas de nube antes de desplegar recursos.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=18]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=19]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=20]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=21]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=22]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=23]]

> [!question]- ¿Qué estándares regulatorios menciona la Clase 6 como ejemplos verificables con Compliance as Code?
> Entre los mencionados en las diapositivas se encuentran CIS, DISA, PCI-DSS, SOC y GDPR.
