---
tipo: concepto
aliases: [Seguridad en redes cloud]
materia: [Cloud Security Fundamentals]
estado: por-repasar
---
# Cloud Networking Security

Disciplina dedicada a proteger las comunicaciones entre servicios en la nube, incluyendo redes virtuales (VPC), balanceadores de carga (*load balancing*), servidores de nombres (DNS), *gateways* y *firewalls* virtuales.

## Explicación
Aunque en la nube no se cableen *switches* ni *routers* físicos, ED5 enfatiza que los activos virtuales deben configurarse con igual minuciosidad (p. 33). Una red segura actúa como línea de defensa frente a ataques de día cero y *exploits* conocidos; en particular, el desafío principal de un *firewall* cloud es desplegarse sin interrumpir conexiones ni aplicaciones existentes (p. 34). La diapositiva 35 ilustra la exposición continua con un mapa de ataques de Imperva (`2,045,064,664 attack requests`).

## Relaciones
- Pilar operativo de [[Cloud Security]] y paso 4 del *Ideal Cloud Security Roadmap*.
- Se enmarca en el [[Modelo de responsabilidad compartida]]: la configuración de redes virtuales y reglas de acceso recae en el cliente.
- Se conecta con [[API Gateway]] y [[Service (Kubernetes)]]: puntos críticos de enrutamiento y exposición de red en microservicios y clústeres.

## Fuentes
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=31]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=32]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=33]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=34]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=35]]

> [!question]- ¿Cuál es el principal desafío al implementar un firewall en la nube según ED5?
> Lograr desplegarlo y aplicar reglas de filtrado sin interrumpir las conexiones de red ni las aplicaciones existentes en la nube privada virtual (VPC) o red cloud (p. 34).
