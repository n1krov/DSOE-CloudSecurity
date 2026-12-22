---
tipo: concepto
aliases: [SecDevOps, Agile sSDLC, Agile Security, Rugged DevOps, DevOps Security]
materia: [Fundamentos de DevSecOps, Kubernetes y Docker, Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# DevSecOps

Filosofía surgida de la fusión de DevOps y SecOps que integra la seguridad de forma sistemática y mayormente automatizada a lo largo del ciclo de vida de desarrollo y operación de software. No es un puesto de trabajo ni un producto comercial, sino una forma de trabajar orientada a desplegar aplicaciones razonablemente seguras de manera continua y rápida.

## Explicación
El enfoque tradicional suele ubicar la seguridad al final del proceso, actuando como un bloqueo manual («decir NO a casi todo»). DevSecOps reconoce que la seguridad absoluta no existe y busca minimizar el riesgo integrando controles desde etapas tempranas dentro del flujo ágil. En el módulo *Seguridad en APIs* aparece como marco general bajo el título de portada *DevSecOps Cloud Security*, y en *Kubernetes y Docker* se lo menciona contextualmente como parte del ecosistema moderno de despliegue con contenedores.

## Relaciones
- Integra [[CI-CD]]: automatiza controles y verificaciones de seguridad dentro del pipeline de integración y entrega.
- Se apoya en [[Cultura DevSecOps]]: requiere alineación entre personas, procesos y herramientas, además de los pilares de [[CALMS]].
- Implementa [[The Three Ways]]: traslada el flujo continuo, la retroalimentación rápida y la cultura de experimentación a la seguridad.
- Aplica [[Shift Left]]: adelanta pruebas y políticas hacia el diseño, el desarrollo y la verificación de código.
- Se operacionaliza con [[GRC]], [[Policy as Code]], [[Compliance as Code]] y [[Seguridad como código]]: convierte requisitos normativos y de seguridad en controles automatizados y auditables.
- Protege entornos basados en [[Microservicios]], [[API]], [[Docker]] y [[Kubernetes]]: aporta prácticas de seguridad a arquitecturas distribuidas en la nube.
- Se enfrenta a la velocidad de despliegue en [[Cloud Security]]: en ED5 (p. 8) se advierte que DevOps suele ir por delante de la seguridad y cada nuevo servicio amplía la superficie de ataque.

## Fuentes
- [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=4]]
- [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=5]]
- [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=10]]
- [[HackademyFundamentosdeDevSecOpsClase2PorqueDevSecOps_pptx-220420-131839.pdf#page=11]]
- [[HackademyFundamentosdeDevSecOpsClase33manerasdepensarDevOpsmsSecuritypptx-220420-131858.pdf#page=5]]
- [[1.- Introducción a la seguridad en APIs.pdf#page=1]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=8]]

> [!question]- ¿Por qué el material afirma que DevSecOps no es un puesto de trabajo ni un producto?
> Porque es una filosofía y cultura de colaboración que fusiona desarrollo, seguridad y operaciones; aunque existan ofertas laborales y herramientas asociadas, comprar software o contratar un rol aislado no reemplaza integrar la seguridad en todo el ciclo de vida.
