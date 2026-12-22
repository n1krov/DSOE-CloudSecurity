---
tipo: concepto
aliases: [Tareas efímeras, Ephemeral environments]
materia: [Cloud Security Fundamentals]
estado: por-repasar
---
# Entornos efímeros

Recursos y cargas de trabajo en la nube con una **duración indeterminada pero corta** que se crean, reciclan y destruyen constantemente para optimizar recursos. Incluyen instancias, direcciones IP, reglas WAF, procesos *batch* y entornos temporales de desarrollo.

## Explicación
Según ED5 (pp. 8, 11–12), los entornos efímeros permiten ejecutar procesos *batch* con artefactos propios dentro de un clúster usando la misma tecnología que los [[Microservicios]]. [[Docker]] y [[Kubernetes]] se han convertido en el estándar para levantar en segundos entornos efímeros similares a producción, aunque este dinamismo complica el monitoreo y las herramientas de seguridad tradicionales.

## Relaciones
- Impulsados por [[Docker]] y [[Kubernetes]]: permiten crear y destruir entornos en segundos compartiendo hardware eficientemente.
- Desafían a [[Cloud Security]]: las herramientas tradicionales no fueron diseñadas para activos tan volátiles.
- Se relacionan con [[Microservicios]]: comparten la misma plataforma y paradigma de ejecución dentro del clúster.

## Fuentes
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=8]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=11]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=12]]

> [!question]- ¿Por qué los entornos efímeros suponen un reto para la seguridad en la nube?
> Porque activos como instancias, IPs y reglas WAF se crean y destruyen continuamente, superando la visibilidad y los controles estáticos de la seguridad tradicional.
