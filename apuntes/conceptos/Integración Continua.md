---
tipo: concepto
aliases: [CI, Continuous Integration, IC]
materia: [Fundamentos de DevSecOps, Seguridad en APIs]
estado: por-repasar
---
# Integración Continua

Práctica de desarrollo originada en el ámbito de ThoughtWorks que exige que los desarrolladores integren su código en un repositorio compartido varias veces al día. Cada integración se verifica automáticamente mediante una compilación (*build*) y la ejecución de pruebas para detectar errores de forma temprana.

## Explicación
Al integrar cambios pequeños con frecuencia en lugar de fusionar grandes bloques al final de un ciclo, se reducen los conflictos y el tiempo necesario para localizar y corregir defectos. Además, la Clase 4 de *Fundamentos de DevSecOps* subraya su valor cultural, ya que acelera la retroalimentación hacia el equipo de desarrollo y sostiene la calidad en entornos de cambio constante. En *Seguridad en APIs* se vincula de forma contextual al explicar el «desarrollo continuo» de microservicios.

## Relaciones
- Parte de [[CI-CD]]: constituye la primera etapa del *pipeline* automatizado.
- Base de [[Entrega Continua]]: prepara artefactos compilados y probados listos para ser liberados.
- Habilita [[Cultura DevSecOps]]: acorta el ciclo de *feedback* y fomenta la responsabilidad compartida por la calidad.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=8]]
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=9]]
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=10]]
- [[HackademyFundamentosdeDevSecOpsClase4CulturayGestinpptx-220420-131929.pdf#page=7]]

> [!question]- ¿Cuál es el objetivo principal de integrar código varias veces al día con pruebas automatizadas?
> Detectar errores e incompatibilidades de manera temprana, mientras el cambio sigue siendo pequeño y fácil de diagnosticar y corregir.
