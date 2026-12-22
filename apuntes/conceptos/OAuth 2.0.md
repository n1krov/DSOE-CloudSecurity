---
tipo: concepto
aliases: [OAuth, OAUTH, Open Authorization]
materia: [Seguridad en APIs]
estado: por-repasar
---
# OAuth 2.0

Estándar abierto de [[Autorización]] (*Open Authorization*) que define flujos (*grant types*) para que una aplicación web, móvil o de escritorio actúe en nombre de un usuario frente a una [[API]] sin necesidad de compartir sus credenciales ni su identidad digital.

## Explicación
La Clase 6 de *Seguridad en APIs* (pp. 4–6) ejemplifica su funcionamiento con una aplicación (LinkedIn) que obtiene permiso para leer los contactos de Google del usuario mediante un *Authorization Server*. Aclara que OAuth 2.0 no define un proceso de registro de usuarios ni exige usar [[JWT]] como formato de token. Entre sus usuarios conocidos figuran Amazon, LinkedIn, Google y PayPal.

> [!note] Agregado por el agente
> La tabla comparativa de la diapositiva 6 de Clase 6 indica «OAuth: tokens de larga duración» vs. «OpenID: tokens de corta duración». En implementaciones actuales, los *access tokens* de OAuth 2.0 suelen ser de corta duración y se renuevan mediante *refresh tokens* de mayor vida útil.

## Relaciones
- Estándar clave de [[Autorización]]: gestiona permisos delegados hacia [[API|APIs]].
- Base de [[OpenID Connect]]: OpenID Connect agrega una capa de autenticación sobre el framework OAuth 2.0.
- Se utiliza junto a [[Seguridad por diseño]]: mencionado en ED1 Clase 5 p. 12 para segmentación y defensa en profundidad en [[Microservicios]].
- Alternativa más robusta frente a [[API Key]]: evita credenciales estáticas compartidas.

## Fuentes
- [[3.- Trabajando con APIs.pdf#page=12]]
- [[6.- Autorización.pdf#page=4]]
- [[6.- Autorización.pdf#page=5]]
- [[6.- Autorización.pdf#page=6]]
- [[HackademyFundamentosdeDevSecOpsClase5CuntaSeguridadesSuficiente_pptx-220420-131951.pdf#page=12]]

> [!question]- ¿Por qué OAuth 2.0 se define como un framework de autorización y no de autenticación?
> Porque su propósito es delegar acceso a recursos protegidos sin exponer las credenciales del usuario; no define un mecanismo estándar de identidad ni un formato obligatorio de `id_token` (eso lo aporta [[OpenID Connect]]).
