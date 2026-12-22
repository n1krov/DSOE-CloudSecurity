---
tipo: concepto
aliases: [Availability Zones, AZ, Regiones cloud]
materia: [Cloud Security Fundamentals]
estado: por-repasar
---
# Regiones y Zonas de Disponibilidad

Modelo de distribución geográfica de los centros de datos de un proveedor cloud. Una **región** es una ubicación geográfica (con impacto en latencia, servicios disponibles y costos), mientras que una **zona de disponibilidad (AZ)** es un centro de datos aislado —o conjunto exclusivo— dentro de una misma región.

## Explicación
Ningún centro de datos físico se comparte entre múltiples zonas de disponibilidad (p. 28). El diagrama de la diapositiva 29 (ejemplo de Azure) muestra cómo tres AZs dentro de una misma región se conectan mediante rutas diversas de fibra óptica y se respaldan con otra región de *Disaster Recovery* dentro de la misma geografía. En la diapositiva 30 se enumeran áreas principales (China, América del Norte, Sudeste Asiático, Asia Oriental y Europa) junto con ejemplos de nomenclatura de Google Cloud (`us-west1`, `us-east4`, `us-east1`, `us-central1`, `europe-west1`, `asia-east1`, `asia-northeast1`, `asia-southeast1`).

## Relaciones
- Soporta protección y residencia de datos en [[Cloud Security]]: el cliente decide en qué región alojar sus datos.
- Sostiene la disponibilidad y *DR/BC Planning* dentro de [[Gestión Cloud]] y [[Cloud Security]].
- Relevante para [[Cloud Compliance]]: la ubicación geográfica de los datos incide en leyes y normativas aplicables.

## Fuentes
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=27]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=28]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=29]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=30]]

> [!question]- ¿Qué diferencia hay entre una región y una zona de disponibilidad?
> Una región es una ubicación geográfica completa de infraestructura cloud (latencia, catálogo y costo), mientras que una zona de disponibilidad es un centro de datos aislado dentro de una sola región, sin compartir instalaciones físicas con otras zonas.
