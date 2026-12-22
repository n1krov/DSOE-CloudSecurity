---
tipo: concepto
aliases: [IR, Respuesta a incidentes en la nube]
materia: [Cloud Security Fundamentals]
estado: por-repasar
---
# Incident Response (IR)

Proceso estructurado para gestionar ciberataques e incidentes de seguridad en entornos cloud, abarcando preparación, detección/identificación, análisis/investigación, contención, erradicación, recuperación y actividad post-incidente.

## Explicación
Según ED5 (p. 41), tres aspectos clave distinguen el IR en la nube del enfoque tradicional: **gobernanza**, **visibilidad** y **[[Modelo de responsabilidad compartida|responsabilidad compartida]]**. El curso presenta tanto el ciclo clásico de cuatro fases (*Preparation → Detection and Analysis → Containment, Eradication, and Recovery → Post-Incident Activity*, p. 41) como una guía operativa de seis etapas (p. 42): preparación (menor privilegio, alta disponibilidad, clasificación de datos), identificación (SIEM), contención (aislar, tráfico forense y *snapshots* de datos y memoria), investigación (forense), erradicación (eliminar recurso comprometido cuidando datos) y recuperación (verificar, revertir contención, monitorear y **renovar claves de cifrado**).

## Relaciones
- Condicionado por el [[Modelo de responsabilidad compartida]]: el proveedor y el cliente tienen visibilidad y deberes distintos durante un incidente.
- Parte de [[Cloud Security]] y paso 5 del *Ideal Cloud Security Roadmap*: busca limitar el radio de exposición de un ataque.
- Se apoya en [[IAM (Gestión de Identidad y Acceso)]] y [[Seguridad por diseño]]: menor privilegio y SIEM reducen el impacto y aceleran la detección.

## Fuentes
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=39]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=40]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=41]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=42]]

> [!question]- ¿Qué tres acciones clave señala ED5 durante la fase de contención en la nube?
> Aislar el recurso comprometido, restringir todo el tráfico (dejando solo el tráfico forense entrante) y tomar instantáneas (*snapshots*) de los datos y la memoria para análisis forense (p. 42).
