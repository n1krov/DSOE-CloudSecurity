---
tipo: concepto
aliases: [Shared Responsibility, Responsabilidad compartida]
materia: [Cloud Security Fundamentals]
estado: por-repasar
---
# Modelo de responsabilidad compartida

Principio de [[Cloud Security]] según el cual la protección de un entorno en la nube se reparte entre el **proveedor cloud** (infraestructura física, cómputo, almacenamiento y red base) y el **cliente** (datos, aplicaciones, identidades, configuraciones y accesos), variando el límite según el modelo de servicio.

## Explicación
ED5 lo refleja en cuatro puntos clave: la matriz de capas On-Premises/IaaS/PaaS/SaaS (p. 10), la cita de Gartner indicando que «al menos el 99 % de las brechas en la nube serán culpa del cliente» (p. 32), el análisis de [[Incident Response (IR)]] en la nube (p. 41) y el diagrama de vulnerabilidades en [[Pentesting Cloud]] (p. 45), donde los atacantes aprovechan errores en el lado *Enterprise* (consola de gestión, [[API Key|API keys]] expuestas en GitHub o credenciales de [[CI-CD]]).

## Relaciones
- Depende de [[Modelos de despliegue y servicio Cloud]]: IaaS, PaaS y SaaS desplazan la frontera de qué capas administra cada parte.
- Condiciona [[Incident Response (IR)]]: es uno de los tres aspectos que diferencian la respuesta a incidentes cloud de la tradicional.
- Exige [[Pentesting Cloud]] sujeto a reglas del proveedor: el cliente no es dueño de la infraestructura subyacente.
- Se refuerza con [[IAM (Gestión de Identidad y Acceso)]] y [[Cloud Networking Security]]: protegen el lado del cliente.

## Fuentes
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=10]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=32]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=41]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=45]]

> [!question]- ¿Qué evidencia ED5 sobre quién suele ser responsable de las brechas de seguridad en la nube?
> La diapositiva 32 cita al Cuadrante Mágico de Gartner (octubre 2018): hasta 2023, al menos el 99 % de las brechas en la nube serían culpa del cliente (mala configuración, accesos, datos o código).
