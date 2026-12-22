---
tipo: concepto
aliases: [Política como código, PaC]
materia: [Fundamentos de DevSecOps]
estado: por-repasar
---
# Policy as Code

Práctica de escribir políticas de cumplimiento, seguridad y excelencia operacional en un lenguaje ejecutable y legible (como HashiCorp Sentinel), en lugar de mantenerlas en documentos estáticos revisados manualmente. Al expresarse como código, las políticas se prueban, revisan por pares, versionan, reutilizan y aplican de forma automática.

## Explicación
La Clase 6 de *Fundamentos de DevSecOps* ilustra este enfoque con un flujo de **HashiCorp Sentinel** y **Terraform Enterprise**: se escribe una regla (por ejemplo, validar que `aws_region` esté permitida dentro de `tfplan`), se crean archivos JSON de prueba (*mocks*) para casos de aprobación y fallo, se verifica con `sentinel test -verbose` y finalmente se aplica automáticamente sin revisión manual en la ruta de cambio.

## Relaciones
- Extiende [[Infraestructura como código]]: evalúa de manera automática los planes y recursos definidos como código.
- Habilita [[GRC]] y [[Compliance as Code]]: traduce normativas y estándares en controles ejecutables y auditables.
- Complementa [[Seguridad como código]]: aplica [[Shift Left]] sobre las aprobaciones de seguridad.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=11]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=12]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=13]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=14]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=15]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=16]]
- [[HackademyFundamentosdeDevSecOpsClase6GobiernoRiesgoyAuditoriapptx-220420-131601.pdf#page=17]]

> [!question]- ¿Cómo se valida una política escrita como código antes de bloquear cambios reales?
> Mediante pruebas automatizadas con casos simulados (*mocks*) de aprobación y fallo, ejecutadas por CLI (por ejemplo, `sentinel test -verbose`), igual que en el desarrollo de software convencional.
