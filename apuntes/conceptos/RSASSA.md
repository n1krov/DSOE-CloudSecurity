---
tipo: concepto
aliases: [RS256]
materia: [Seguridad en APIs]
estado: por-repasar
---
# RSASSA

Algoritmo criptográfico de firma **asimétrica** mostrado en la diapositiva 5 de la Clase 4 de *Seguridad en APIs* (`rsassa(${base64(cabecera)}.${base64(datos)}, privateKey, sha256)`) para garantizar la integridad de un [[JWT]].

## Explicación
Al igual que ocurre con [[HMAC]], la diapositiva 8 dedicada específicamente a RSASSA está vacía (solo muestra el título), pero el esquema general de la diapositiva 5 la marca como opción recomendada con un ícono de llave verificada.

> [!note] Agregado por el agente
> RSASSA es la familia de algoritmos de firma basados en RSA (`RS256` cuando usa SHA-256). Solo el servidor de autorización conserva la **clave privada** para firmar tokens, mientras que los microservicios o API Gateways únicamente requieren la **clave pública** para verificarlos.

## Relaciones
- Firma tokens [[JWT]]: alternativa asimétrica (`RS256`) para asegurar integridad.
- Contrasta con [[HMAC]]: evita distribuir el secreto de firma entre los servicios consumidores.

## Fuentes
- [[4.- Json Web Tokens.pdf#page=5]]
- [[4.- Json Web Tokens.pdf#page=8]]

> [!question]- ¿Por qué RSASSA (`RS256`) suele preferirse sobre HMAC en microservicios y proveedores de identidad?
> Porque permite que solo el emisor posea la clave privada para firmar, mientras cualquier API verifica la firma usando únicamente la clave pública.
