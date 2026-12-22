---
tipo: concepto
aliases: [HS256]
materia: [Seguridad en APIs]
estado: por-repasar
---
# HMAC

Algoritmo criptográfico de firma **simétrica** mostrado en la diapositiva 5 de la Clase 4 de *Seguridad en APIs* (`hmac(${base64(cabecera)}.${base64(datos)}, secret, sha256)`) para proteger la integridad de un [[JWT]].

## Explicación
La diapositiva 7 dedicada específicamente a HMAC se encuentra vacía (solo incluye el título), mientras que el diagrama de la diapositiva 5 señala este esquema con un ícono de alerta debido a su dependencia de un secreto compartido.

> [!note] Agregado por el agente
> HMAC significa *Hash-based Message Authentication Code*. Al ser simétrico (`HS256`), el emisor y cada servidor que valide el token deben compartir exactamente el mismo secreto: si ese secreto se filtra o se reparte entre demasiados servicios, cualquiera de ellos podría emitir tokens falsos válidos.

## Relaciones
- Firma tokens [[JWT]]: alternativa simétrica (`HS256`) para asegurar integridad.
- Contrasta con [[RSASSA]]: esquema asimétrico que evita compartir la clave de firma.

## Fuentes
- [[4.- Json Web Tokens.pdf#page=5]]
- [[4.- Json Web Tokens.pdf#page=7]]

> [!question]- ¿Qué riesgo operativo presenta firmar JWT con HMAC (`HS256`) en arquitecturas con múltiples microservicios?
> Que todos los servicios que necesitan verificar el token deben poseer el mismo secreto compartido que sirve para firmarlo, ampliando la superficie de exposición.
