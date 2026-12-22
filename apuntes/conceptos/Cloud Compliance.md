---
tipo: concepto
aliases: [Cumplimiento cloud, Normativas cloud]
materia: [Cloud Security Fundamentals]
estado: por-repasar
---
# Cloud Compliance

Conjunto de prácticas y controles destinados a asegurar que los servicios y datos alojados en la nube cumplan con las leyes, regulaciones sectoriales, contratos y estándares internacionales aplicables.

## Explicación
ED5 remarca que el cumplimiento debe abordarse **desde el inicio del análisis** de adopción cloud, no una vez que el servicio ya está en producción (p. 37). Lo divide en tres pilares (p. 38):
- **Leyes y regulaciones:** identificar las obligaciones legales (como CSA STAR y normativas locales por industria) e implantar los controles correspondientes.
- **Estándares:** marcos como **ISO 27001 / ISO 27017** y **NIST SP 800-53**.
- **Auditorías:** revisiones internas o externas para evaluar el nivel real de cumplimiento.

## Relaciones
- Dimensión específica de [[GRC]] en la nube: se alinea con gobierno y gestión de riesgos.
- Se automatiza mediante [[Compliance as Code]] y [[Policy as Code]]: traslada las verificaciones normativas al *pipeline* [[CI-CD]].
- Se apoya en [[IAM (Gestión de Identidad y Acceso)]] y [[Regiones y Zonas de Disponibilidad]]: control de acceso y residencia geográfica de datos.

## Fuentes
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=36]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=37]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=38]]

> [!question]- ¿Qué estándares técnicos cita ED5 como base frecuente para implementar controles de Cloud Compliance?
> **ISO 27001 / ISO 27017** y **NIST SP 800-53** (además de mencionar **STAR** y normativas locales por industria en p. 37).
