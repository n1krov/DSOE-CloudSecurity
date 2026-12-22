---
tipo: concepto
aliases: [CI/CD, pipeline CI/CD, tubería CI/CD]
materia: [Fundamentos de DevSecOps, Kubernetes y Docker, Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# CI-CD

Conjunto de prácticas y procesos automatizados que forman la columna vertebral de los entornos modernos de DevOps y [[DevSecOps]]. Define el recorrido (*pipeline*) mediante el cual el código se integra, compila, prueba, entrega y despliega hacia entornos productivos.

## Explicación
El material de *Fundamentos de DevSecOps* destaca que no existe una única implementación canónica de CI/CD: cada organización adapta su *pipeline* según su tamaño, madurez tecnológica y restricciones regulatorias. El flujo encadena tres prácticas progresivas: [[Integración Continua]] (CI), [[Entrega Continua]] (CD con aprobación manual a producción) y [[Despliegue Continuo]] (CD totalmente automatizado). En *Seguridad en APIs* se relaciona de forma contextual con el «desarrollo continuo» de [[Microservicios]], y en *Kubernetes y Docker* como contexto del despliegue ágil con contenedores.

## Relaciones
- Compuesto por [[Integración Continua]], [[Entrega Continua]] y [[Despliegue Continuo]]: representan las etapas sucesivas desde el *commit* hasta producción.
- Es el vehículo de [[DevSecOps]] y [[Shift Left]]: permite ejecutar controles y pruebas de seguridad en cada cambio de código.
- Integra herramientas de [[AST (Application Security Testing)]]: automatiza el análisis de vulnerabilidades dentro del *pipeline*.
- Permite aplicar [[Compliance as Code]] y [[Policy as Code]]: valida políticas antes de desplegar cambios en infraestructura o aplicaciones.
- Vector de riesgo en [[Pentesting Cloud]]: ED5 (p. 45) ilustra cómo el *phishing* de credenciales administrativas del *pipeline* CI/CD puede derivar en el despliegue de aplicaciones comprometidas.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=6]]
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=7]]
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=15]]
- [[HackademyFundamentosdeDevSecOpsClase1Introduccinpptx-220420-131820.pdf#page=16]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=45]]

> [!question]- ¿Qué diferencia a las dos interpretaciones de la sigla CD dentro de CI/CD?
> Entrega Continua (*Continuous Delivery*) mantiene el software siempre listo para liberar pero conserva un paso manual hacia producción; Despliegue Continuo (*Continuous Deployment*) automatiza también la promoción final a producción cuando todas las pruebas pasan.
