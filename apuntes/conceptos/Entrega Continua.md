---
tipo: concepto
aliases: [CD, Continuous Delivery]
materia: [Fundamentos de DevSecOps, Seguridad en APIs]
estado: por-repasar
---
# Entrega Continua

Extensión natural de la [[Integración Continua]] en la que el software se mantiene en un estado siempre liberable y se despliega automáticamente en entornos previos (*staging* o pruebas). La publicación final en producción permanece como una decisión manual controlada por el equipo o el negocio.

## Explicación
Inspirada en el libro *Continuous Delivery* (2010), esta práctica busca transformar la entrega de software —tradicionalmente dolorosa y riesgosa— en un proceso repetible y de bajo riesgo mediante el ciclo *Develop → Build → Test → Deploy → Release*. Mantener el paso a producción manual permite respetar aprobaciones regulatorias, ventanas de negocio o validaciones adicionales antes de exponer el cambio a usuarios finales.

## Relaciones
- Extiende [[Integración Continua]]: añade el empaquetado, las pruebas ampliadas y la preparación del despliegue.
- Precede a [[Despliegue Continuo]]: la única diferencia clave es si el paso a producción es manual o automático.
- Parte de [[CI-CD]]: conforma el tramo intermedio del *pipeline* moderno.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=11]]
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=12]]
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=13]]

> [!question]- ¿Qué condición garantiza la Entrega Continua incluso cuando no se despliega automáticamente a producción?
> Que cada cambio validado deja una versión potencialmente liberable y lista para pasar a producción de forma confiable mediante una aprobación manual.
