---
tipo: concepto
aliases: [Secure by design]
materia: [Fundamentos de DevSecOps]
estado: por-repasar
---
# Seguridad por diseño

Enfoque continuo y diligente que integra la seguridad como una disciplina central desde la concepción y el diseño de cualquier sistema de TI, en lugar de añadirla como parche posterior. Su aplicación depende directamente del contexto de negocio, arquitectura y riesgos de cada organización.

## Explicación
La Clase 5 de *Fundamentos de DevSecOps* sitúa la *Seguridad por diseño* en el corazón del modelo contextual entre desarrollo, seguridad y operaciones. Entre los elementos concretos que enumera la tabla de la diapositiva 12 se encuentran: clasificación de datos, cifrado por defecto, tokenización, arquitecturas de [[Microservicios]] con [[OAuth 2.0]] para segmentación y defensa en profundidad, fortalecimiento de seguridad de [[Contenedor|contenedores]] en tiempo de ejecución y políticas, SIEM por defecto y automatización.

## Relaciones
- Núcleo contextual de [[DevSecOps]]: orienta qué controles tienen sentido según el riesgo del sistema.
- Complementa [[Shift Left]]: traslada las decisiones defensivas al momento mismo del diseño.
- Abarca [[Contenedor]] y [[Microservicios]]: contempla controles de ejecución en contenedores y autorización en servicios distribuidos.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=10]]
- [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=11]]
- [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=12]]

> [!question]- ¿Por qué el material señala que la seguridad se define «por contexto»?
> Porque los controles adecuados dependen de los activos críticos, los requisitos del negocio, las regulaciones y la arquitectura específica de cada sistema, en lugar de aplicar una receta idéntica a todos.
