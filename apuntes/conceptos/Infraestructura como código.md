---
tipo: concepto
aliases: [IaC, Infrastructure as Code]
materia: [Fundamentos de DevSecOps]
estado: por-repasar
---
# Infraestructura como código

Práctica que consiste en definir, aprovisionar y gestionar la infraestructura tecnológica mediante archivos de código declarativos o scripts versionables, en lugar de configurarla manualmente. Permite aplicar pruebas, revisión por pares, control de versiones y reutilización de componentes.

## Explicación
El material de *Fundamentos de DevSecOps* incluye la IaC dentro de la dimensión de automatización de [[CALMS]] y destaca herramientas como Terraform, Nomad, Chef, AWS CloudFormation y plantillas de Azure. Además, al quedar expresada como artefactos de código, la infraestructura puede ser auditada y validada automáticamente en busca de desvíos de seguridad o cumplimiento antes de ser aplicada.

## Relaciones
- Base directa de [[Policy as Code]] y [[Compliance as Code]]: las políticas automatizadas inspeccionan los planes y plantillas de IaC.
- Componente de [[CALMS]]: materializa la automatización repetible de entornos.
- Se integra en [[Shift Left]]: permite detectar configuraciones inseguras sobre artefactos de infraestructura antes del despliegue.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase4CulturayGestinpptx-220420-131929.pdf#page=4]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=13]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=23]]

> [!question]- ¿Qué ventajas habilita tratar la infraestructura como código frente a la configuración manual?
> Versionado, revisión por pares, reutilización, pruebas automatizadas y aplicación automática de políticas de seguridad antes de crear o modificar recursos.
