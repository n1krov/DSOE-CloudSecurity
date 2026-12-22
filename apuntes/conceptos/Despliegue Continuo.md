---
tipo: concepto
aliases: [Continuous Deployment]
materia: [Fundamentos de DevSecOps, Seguridad en APIs]
estado: por-repasar
---
# Despliegue Continuo

Etapa siguiente a la [[Entrega Continua]] en la que cada cambio que supera las pruebas automatizadas del *pipeline* se promueve automáticamente a producción, sin intervención manual. Permite realizar múltiples lanzamientos diarios siempre que no existan restricciones regulatorias o de negocio que exijan aprobación humana.

## Explicación
Al eliminar el cuello de botella manual en la salida a producción, el Despliegue Continuo reduce el tamaño de cada lote desplegado, facilita detectar qué cambio causó un problema y acelera la llegada de valor a los usuarios. Sin embargo, exige una alta madurez en pruebas automatizadas, controles de seguridad integrados y monitoreo en producción. En el material de *Fundamentos de DevSecOps* aparece también escrito como «Despliegue Continua» en la diapositiva 13 de la Clase 1.

## Relaciones
- Extiende [[Entrega Continua]]: automatiza la promoción final a producción eliminando el paso manual.
- Parte de [[CI-CD]]: representa el nivel más alto de automatización dentro del *pipeline*.
- Requiere [[DevSecOps]] y [[Shift Left]]: la ausencia de revisión manual final obliga a automatizar las verificaciones de seguridad antes del despliegue.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=13]]
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=14]]
- [[HackademyFundamentosdeDevSecOpsClase4CulturayGestinpptx-220420-131929.pdf#page=7]]

> [!question]- ¿Cuándo podría una organización elegir Entrega Continua en lugar de Despliegue Continuo?
> Cuando existen exigencias regulatorias, auditorías obligatorias o decisiones comerciales que requieren una aprobación humana explícita antes de liberar cambios a producción.
