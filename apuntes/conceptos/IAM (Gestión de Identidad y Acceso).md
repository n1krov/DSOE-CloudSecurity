---
tipo: concepto
aliases: [IAM, Identity and Access Management, Gestión de Identidad y Acceso]
materia: [Cloud Security Fundamentals]
estado: por-repasar
---
# IAM (Gestión de Identidad y Acceso)

Marco de procesos, políticas y herramientas que permite determinar **quién es un usuario** ([[Autenticación]]) y **qué se le permite hacer** ([[Autorización]]) dentro de un entorno cloud u organizacional.

## Explicación
Además de prevenir robo de identidad y acceso no autorizado, IAM facilita el cumplimiento normativo (HIPAA, PCI, GDPR), reduce costos de mantenimiento al centralizar políticas (por ejemplo, contraseñas) y mejora la experiencia del usuario habilitando [[Single Sign-On (SSO)]] (p. 21). La infografía de Fujitsu (p. 20) destaca como mayores desafíos gestionar identidades entre entornos de aplicación (61 %) e integrarlas con soluciones de seguridad existentes (35 %, 50 % en grandes empresas), y como principales preocupaciones ampliar el acceso a no empleados (59 %), controles incómodos ignorados (43 %), falta de políticas IAM (33 %), reutilización de contraseñas (29 %) y credenciales robadas (24 %).

## Relaciones
- Coordina [[Autenticación]] y [[Autorización]]: verifica identidad mediante factores/MFA y asigna permisos de acceso.
- Habilita [[Single Sign-On (SSO)]]: mejora la usabilidad al evitar múltiples contraseñas.
- Pilar fundamental de [[Cloud Security]] y del *Ideal Cloud Security Roadmap*: segundo paso tras el inventario de cuentas.
- Se apoya en [[Proveedor de Identidad (IdP)]] y [[Control de acceso basado en roles (RBAC)]]: implementa federación y gestión de permisos escalable.

## Fuentes
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=16]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=17]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=18]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=19]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=20]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=21]]

> [!question]- ¿Qué cuatro razones principales justifica ED5 para implementar IAM?
> Seguridad (prevenir robo de identidad y accesos ilegales), cumplimiento normativo (HIPAA, PCI, GDPR), reducción de costos y mantenibilidad (cambios centralizados de políticas) y mejor experiencia de usuario mediante [[Single Sign-On (SSO)|SSO]] (p. 21).
