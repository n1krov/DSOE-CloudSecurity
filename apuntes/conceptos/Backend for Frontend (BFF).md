---
tipo: concepto
aliases: [BFF, Backend for frontend]
materia: [Seguridad en APIs]
estado: por-repasar
---
# Backend for Frontend (BFF)

Patrón arquitectónico que interpone una capa de [[Microservicios]] específicos para cada tipo de cliente (Android, iOS, Web) actuando como proxy y adaptador entre los clientes finales y los microservicios internos de negocio.

## Explicación
La Clase 3 de *Seguridad en APIs* (pp. 14–17) plantea el problema de tener un único servicio (por ejemplo, *Transferencias*) consumido por múltiples canales con distintas necesidades de datos. Frente a la «Solución A» (duplicar la lógica de negocio y el acceso a la base de datos por cliente), la «Solución B» (BFF) separa la capa de adaptación (*BFF Android*, *BFF iOS*, *BFF Web*) de la capa de negocio (*Transferencias*, *Pagos*). Así mejora la experiencia de usuario y permite evolucionar cada canal sin afectar a los demás ni duplicar lógica central.

## Relaciones
- Se apoya en [[API Gateway]]: suele situarse detrás de un `API Gateway BFF` que dirige cada canal a su BFF correspondiente.
- Organiza [[Microservicios]]: separa responsabilidades de presentación por canal de la lógica de negocio.
- Gestiona [[Autenticación]] en esquemas B2C/B2B: en las Clases 5 y 6 aparece en ejemplos con cookies `httpOnly`, `BFF Login`, `BFF Home Web`, `BFF Cards` y `BFF Merchants`.

## Fuentes
- [[3.- Trabajando con APIs.pdf#page=14]]
- [[3.- Trabajando con APIs.pdf#page=15]]
- [[3.- Trabajando con APIs.pdf#page=16]]
- [[3.- Trabajando con APIs.pdf#page=17]]
- [[5.- Autenticación en APIs.pdf#page=4]]
- [[5.- Autenticación en APIs.pdf#page=5]]
- [[5.- Autenticación en APIs.pdf#page=6]]

> [!question]- ¿Qué ventaja tiene el patrón BFF («Solución B») frente a duplicar un microservicio de negocio por cada cliente («Solución A»)?
> Evita duplicar la lógica de negocio y el acceso a datos, permitiendo adaptar payloads y cambios de experiencia para Android, iOS y Web de manera independiente.
