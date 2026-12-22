---
tipo: concepto
aliases: [IaaS, PaaS, SaaS, Nube pública, Nube privada, Nube híbrida, Multicloud]
materia: [Cloud Security Fundamentals]
estado: por-repasar
---
# Modelos de despliegue y servicio Cloud

Clasificación fundamental de la computación en la nube según **quién posee y opera la infraestructura** (pública, privada de terceros, privada interna, *multicloud* e híbrida) y **qué capas tecnológicas administra el proveedor** frente al cliente (*On-Premises/DIY*, *IaaS*, *PaaS* y *SaaS*).

## Explicación
La diapositiva 6 de ED5 repasa cinco entornos de despliegue:
- **Nube pública:** infraestructura compartida multiusuario ofrecida por un proveedor.
- **Nube privada de terceros:** nube dedicada de uso exclusivo gestionada externamente.
- **Nube privada interna:** centro de datos privado propio de un solo usuario.
- **Varias nubes (*multicloud*):** dos o más proveedores independientes.
- **Nube híbrida:** combinación de nube privada (de terceros o *in situ*) con una o más nubes públicas.

A su vez, la matriz visual de la diapositiva 10 contrasta cuatro niveles de servicio —**On-Premises/DIY**, **IaaS** (*Infrastructure as a Service*), **PaaS** (*Platform as a Service*) y **SaaS** (*Software as a Service*)— mostrando cómo al avanzar hacia SaaS el proveedor asume más capas (desde redes y servidores hasta aplicaciones), mientras el cliente conserva siempre el control de sus **datos**.

## Relaciones
- Determina el [[Modelo de responsabilidad compartida]]: cada modelo de servicio define qué capas protege el proveedor y cuáles el cliente.
- Enmarca [[Cloud Security]] y [[Gestión Cloud]]: los controles varían según si se administra infraestructura propia o un servicio gestionado.

## Fuentes
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=6]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=7]]
- [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=10]]

> [!question]- ¿Qué capa permanece bajo control del cliente incluso en el modelo SaaS según el diagrama de la diapositiva 10?
> La capa de **Data** (datos); las demás capas —desde *Networking* hasta *Applications*— pasan a ser gestionadas por el proveedor.
