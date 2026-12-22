---
tipo: concepto
aliases: [API Keys]
materia: [Seguridad en APIs, Cloud Security Fundamentals]
estado: por-repasar
---
# API Key

Token o clave de seguridad mencionada en la Clase 3 de *Seguridad en APIs* para controlar y autenticar el acceso a una [[API]], junto con la autenticación básica (`Basic base64(usuario:password)`) y [[OAuth 2.0]].

## Explicación
El material únicamente la enumera como una de las opciones básicas de tokens para proteger APIs, sin profundizar en mecanismos de generación, almacenamiento seguro ni rotación.

## Relaciones
- Protege una [[API]]: alternativa básica de control de acceso frente a esquemas federados como [[OAuth 2.0]].
- Riesgo de exposición en [[Pentesting Cloud]] y [[Modelo de responsabilidad compartida]]: ED5 (p. 45) ilustra el robo de API keys expuestas en repositorios públicos de GitHub.

## Fuentes
- [[3.- Trabajando con APIs.pdf#page=12]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=45]]

> [!question]- ¿Con qué otros dos mecanismos de seguridad se enumera la API Key en la Clase 3?
> Con autenticación básica HTTP (`Basic` con usuario y contraseña codificados en Base64) y con [[OAuth 2.0]].
