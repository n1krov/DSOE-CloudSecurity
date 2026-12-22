---
tipo: apunte
materia: Cloud Security Fundamentals
fuente: "[[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf]]"
---
# ED5 — Cloud Security Fundamentals

Docente: **Eric Balderrama** (Abogado, CISO, triatleta). Presentación de 52 diapositivas que recorre los fundamentos de la seguridad en la nube: entornos y desafíos cloud, [[Cloud Security]], [[IAM (Gestión de Identidad y Acceso)|IAM]], [[Gestión Cloud]], protección de datos y [[Regiones y Zonas de Disponibilidad]], [[Cloud Networking Security]], [[Cloud Compliance]], [[Incident Response (IR)]], [[Pentesting Cloud]] y hoja de ruta final.

## Ideas principales
- **La nube cambia las reglas de la seguridad**: los entornos dinámicos, efímeros y de alto ritmo de despliegue superan a las herramientas tradicionales y requieren controles específicos de identidad, configuración, datos, red y respuesta continua.
- **Modelos y entorno**: es clave distinguir nube pública, privada (de terceros o interna), *multicloud* e híbrida, así como [[Modelos de despliegue y servicio Cloud|IaaS, PaaS y SaaS]] bajo el [[Modelo de responsabilidad compartida]].
- **IAM y Gestión Cloud**: saber quién es un usuario y qué puede hacer (factores de autenticación, MFA, SSO y políticas) se complementa con gobierno, automatización, monitoreo continuo y optimización de costos.
- **Resiliencia geográfica y red**: la protección de datos se apoya en [[Regiones y Zonas de Disponibilidad]]; las redes virtuales (firewalls, *load balancers*, DNS, gateways) exigen el mismo rigor que las redes físicas.
- **Cumplimiento, incidentes y pentesting**: el *compliance* debe plantearse desde el inicio; la respuesta a incidentes en cloud incorpora gobernanza, visibilidad y responsabilidad compartida; y las pruebas de penetración deben respetar las reglas de compromiso de cada proveedor.

## Desarrollo

### 1. Los desafíos de seguridad en la nube (pp. 4–12)
> «La nube lo cambia todo, incluso la seguridad.» *(p. 5)*

#### Tipos de entornos cloud (p. 6)
La diapositiva 6 (titulada con la errata `RECAPT - ENTORNOS CLOUDS`) repasa cinco entornos:
- **Nube pública:** servicios multiusuario donde el cliente comparte servidores de un proveedor con otros clientes.
- **Nube privada de terceros:** servicio dedicado que brinda uso exclusivo de una nube propia.
- **Nube privada interna:** servidores de un solo usuario operados desde el propio centro de datos privado.
- **Varias nubes (*multicloud*):** combinación de dos o más proveedores independientes (públicos o privados).
- **Nube híbrida:** combinación de nube privada (de terceros o *in situ*) con una o más nubes públicas.

#### Comparativa de servicios y modelos de servicio (pp. 7 y 10)
![[ed5-p07-comparativa-servicios-cloud.png]]
Comparativa de servicios de cómputo (*Shared Web hosting* y *Virtual Server*) entre AWS, Azure, Google Cloud, IBM Cloud, Oracle Cloud, Alibaba Cloud y Huawei Cloud, referenciada al proyecto `https://comparecloud.in` ([[Modelos de despliegue y servicio Cloud]]).
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=7]] (diapositiva 7).

![[ed5-p10-modelos-servicio-cloud.png]]
Matriz de capas gestionadas entre **On-Premises/DIY**, **IaaS**, **PaaS** y **SaaS**: en gris oscuro figuran las capas administradas por el cliente y en celeste las gestionadas por el proveedor. Ilustra la base de los [[Modelos de despliegue y servicio Cloud]] y del [[Modelo de responsabilidad compartida]].
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=10]] (diapositiva 10).

> [!note] Agregado por el agente
> La diapositiva 10 contiene únicamente la imagen sin texto extraíble ni leyenda explícita de colores; siguiendo el estándar del diagrama, los bloques oscuros corresponden a la responsabilidad del cliente (*On-Premises* gestiona todo; *SaaS* solo los datos) y los celestes a la del proveedor.

#### Desafíos y riesgos principales (pp. 8–9)
- **[[Microservicios]]:** dividir aplicaciones en funciones discretas aporta flexibilidad y eficiencia, pero incrementa la complejidad de la seguridad.
- **DevOps / [[DevSecOps]]:** los despliegues diarios o por hora suelen adelantarse a la seguridad, y cada nuevo servicio amplía la superficie de ataque.
- **[[Entornos efímeros]]:** instancias, direcciones IP, reglas WAF y otros activos se reciclan, destruyen y recrean constantemente para optimizar recursos.
- **Riesgos más comunes (p. 9):**
  1. Riesgos de infraestructura cloud (plataformas heredadas incompatibles, interrupciones de almacenamiento de terceros).
  2. Amenazas internas por errores humanos (mala configuración de controles de acceso).
  3. Amenazas externas maliciosas (*malware*, *phishing*, DDoS).

#### Tareas efímeras con Docker y Kubernetes (pp. 11–12)
El material define lo efímero como aquello de **duración indeterminada pero corta**. Permite ejecutar procesos *batch* independientes con su propio artefacto dentro del clúster usando la misma tecnología que los microservicios. En la diapositiva 12 se destaca que [[Docker]] y [[Kubernetes]] se convirtieron en el «estándar» para correr aplicaciones en la nube y levantar en segundos entornos de desarrollo efímeros similares a producción.

### 2. ¿Qué es Cloud Security y cómo funciona? (pp. 13–15)
[[Cloud Security]] abarca las tecnologías, controles, procesos y políticas combinados para proteger sistemas, datos e infraestructura en la nube. Es un subdominio de la seguridad informática y de la seguridad de la información (p. 13).

![[ed5-p14-pilares-cloud-security.png]]
Esquema con los seis pilares que rodean a [[Cloud Security]]: *Data Security*, *Availability*, *Compliance* (escrito «Compilance» en la imagen original), *DR/BC Planning* (recuperación ante desastres y continuidad de negocio), *Governance* ([[GRC]]) e *Identity and Access Management* ([[IAM (Gestión de Identidad y Acceso)|IAM]]).
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=14]] (diapositiva 14).

La seguridad tradicional no alcanza porque nunca se diseñó para entornos fluidos de alto acceso (p. 15). Proteger la nube exige esfuerzos dedicados en: gestión de identidad y accesos, gestión y configuración, protección y automatización de datos, seguridad en redes cloud, y *compliance*, respuesta a incidentes y *pentest* continuo.

### 3. Identidad y Accesos — IAM (pp. 16–21)
La [[IAM (Gestión de Identidad y Acceso)|Gestión de Identidad y Acceso (IAM)]] permite saber **quién es un usuario** ([[Autenticación]]) y **qué se le permite hacer** ([[Autorización]]), reforzando el cumplimiento normativo con políticas integrales de seguridad, auditoría y acceso (p. 17).

- **Factores de autenticación (p. 18):**
  - *Algo que sabe:* contraseña o PIN.
  - *Algo que tiene:* móvil o tarjeta de ID.
  - *Algo que es:* huella digital o voz.

![[ed5-p19-ejemplo-iam-mfa.png]]
Flujo de ejemplo de [[IAM (Gestión de Identidad y Acceso)|IAM]] con [[Autenticación|autenticación multifactor (MFA)]]: el usuario inicia sesión desde cualquier dispositivo o plataforma, supera la validación combinando factores (contraseña, biometría, tarjeta/token) y accede a distintos entornos (*Your Cloud*, *Your Network* o cualquier otro proveedor).
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=19]] (diapositiva 19).

![[ed5-p20-desafios-preocupaciones-iam.png]]
Infografía de Fujitsu con los principales desafíos de IAM (61 % gestión de identidad a través de entornos de aplicación; 35 % integración con soluciones actuales —50 % en grandes empresas—; 35 % reunir e informar pautas de acceso) y preocupaciones de seguridad (59 % ampliar base de usuarios a no empleados; 43 % controles incómodos ignorados/subvertidos; 33 % falta de políticas IAM; 29 % reutilización de contraseñas; 24 % credenciales robadas).
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=20]] (diapositiva 20).

**Por qué implementar IAM (p. 21):** seguridad (prevenir robo de identidad y acceso ilegal), cumplimiento (HIPAA, PCI, GDPR), reducción de costos y mantenibilidad (cambiar una política de contraseñas de una sola vez) y mejor experiencia de usuario mediante [[Single Sign-On (SSO)]].

### 4. Gestión Cloud (pp. 22–25)
La [[Gestión Cloud]] es la forma en que los administradores controlan y organizan todos los productos y servicios ejecutados en la nube: control de acceso, usuarios, datos, aplicaciones y capacidad de adaptarse rápidamente a cambios (p. 23).

**Beneficios clave (p. 24):**
- **Governance sólido** ([[GRC]]): uso controlado y mayor visibilidad.
- **Eficiencia operativa:** gestión automatizada para reducir intervención manual.
- **Seguridad y cumplimiento normativo:** monitorización y gestión continua.
- **Resiliencia y continuidad de negocio:** foco en la tríada CIA (Confidencialidad, Integridad y *Accesibilidad* [sic: Disponibilidad]).
- **Optimización constante:** presupuestos, asignación de recursos, gasto y rendimiento.

> «Las nubes establecen las reglas, y la gestión se encarga de aplicarlas.» *(p. 25)* — El *cloud computing* provee los servicios y recursos virtuales; la [[Gestión Cloud]] combina software, automatización, políticas, control y personas para gobernarlos.

### 5. Protección de datos y Regiones/Zonas de Disponibilidad (pp. 26–30)
Los proveedores resguardan los datos con estrictos controles en centros de datos distribuidos; cada cliente decide en qué región y servidor desea alojar su información (p. 27).

- **Región de disponibilidad (p. 28):** ubicación geográfica de centros de datos cloud; varía en latencia, cartera de soluciones y costos.
- **Zona de disponibilidad (*Availability Zone*):** centro de datos aislado dentro de una sola región (puede abarcar varios centros físicos, sin compartirse entre distintas zonas).

![[ed5-p29-regiones-zonas-disponibilidad.png]]
Esquema ilustrativo de [[Regiones y Zonas de Disponibilidad]] (ejemplo de Azure): una *Azure Region* agrupa tres *Availability Zones* interconectadas mediante rutas diversas de fibra óptica, y se enlaza con otra región de *Disaster Recovery* dentro de una *Azure Geography*. Junto al diagrama, la diapositiva enlaza documentación de AWS, Azure y Google Cloud.
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=29]] (diapositiva 29).

![[ed5-p30-areas-principales-regiones.png]]
Ejemplo de organización de regiones y zonas por área geográfica (*Americas*, *Europe*, *Asia*) usando la nomenclatura de Google Cloud (`us-west1`, `us-east4`, `us-east1`, `us-central1`, `europe-west1`, `asia-east1`, `asia-northeast1`, `asia-southeast1`), complementando la lista textual de la izquierda (China, América del Norte, Sudeste Asiático, Asia Oriental y Europa).
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=30]] (diapositiva 30).

### 6. Cloud Networking Security (pp. 31–35)
> «Hasta 2023, al menos el 99 % de las brechas de seguridad en la nube serán culpa del cliente.» — Cuadrante Mágico de Gartner, octubre 2018 *(p. 32)*.

La [[Cloud Networking Security]] protege las comunicaciones entre servicios: redes virtuales, balanceadores de carga (*load balancing*), servidores de nombres (DNS), *gateways*, entre otros (p. 33). Aunque no haya cables ni *switches* físicos que conectar, los activos virtuales deben configurarse con igual rigor. Una red segura actúa como defensa frente a ataques de día cero y *exploits* conocidos; el desafío principal de un *firewall* en la nube es implementarlo sin interrumpir conexiones o aplicaciones existentes en VPC o redes cloud (p. 34).

![[ed5-p35-cyber-threat-attack-map.png]]
Captura estática de un mapa global de ataques de Imperva (al pie de la diapositiva se indica `2,045,064,664 attack requests - Fuente: imperva.com`), señalando eventos en *United States*, *Belize*, *Switzerland*, *Finland* y *Kenya* para ilustrar la exposición constante en Internet dentro de [[Cloud Networking Security]].
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=35]] (diapositiva 35).

### 7. Compliance (pp. 36–38)
El [[Cloud Compliance]] debe plantearse desde el inicio del análisis de adopción cloud, no una vez que el servicio ya está en producción (p. 37). Se apoya en tres ejes (p. 38):
- **Leyes y regulaciones:** identificar la normativa aplicable (p. ej., normativas locales por industria o CSA STAR) y derivar los controles necesarios.
- **Estándares:** marcos como **ISO 27001 / ISO 27017** y **NIST SP 800-53**.
- **Auditorías:** evaluaciones internas o externas para verificar el cumplimiento de leyes, regulaciones y contratos (relacionado con [[GRC]]).

### 8. Incident Response en la nube (pp. 39–42)
El [[Incident Response (IR)]] en la nube gestiona ciberataques abarcando detección, análisis, contención, erradicación y recuperación (p. 40). Tres aspectos clave lo diferencian del IR tradicional (p. 41): **gobernanza**, **visibilidad** y **[[Modelo de responsabilidad compartida|responsabilidad compartida]]**.

![[ed5-p41-ciclo-incident-response.png]]
Ciclo iterativo de cuatro fases del [[Incident Response (IR)]]: *Preparation* → *Detection and Analysis* → *Containment, Eradication, and Recovery* → *Post-Incident Activity*, con flecha de retroalimentación hacia la preparación para mejorar continuamente la postura de seguridad.
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=41]] (diapositiva 41).

#### Planificación de 6 etapas para un IR exitoso (p. 42)
| Etapa | Acciones clave indicadas en la diapositiva |
| --- | --- |
| **Preparación** | Menores privilegios, gestión de riesgo por capas, arquitectura de alta disponibilidad y clasificación de datos. |
| **Identificación** | Monitoreo continuo y uso de un SIEM para correlacionar indicadores de eventos con otros registros. |
| **Contención** | Aislar el recurso comprometido, restringir tráfico (dejando solo tráfico forense entrante) y tomar instantáneas de datos y memoria. |
| **Investigación** | Correlación de eventos y análisis forense para determinar qué pasó, cuándo y si la amenaza sigue viable. |
| **Erradicación** | Eliminar infecciones/compromisos; en muchos casos se destruye el recurso (con cuidado adicional sobre los datos). |
| **Recuperación** | Verificar erradicación, revertir contención, monitorear activamente y **renovar claves de cifrado**. |

### 9. Pentesting Cloud (pp. 43–47)
El [[Pentesting Cloud]] simula ciberataques controlados para hallar brechas de seguridad en sistemas cloud (p. 44). Dado que el cliente consume infraestructura, plataforma o software como servicio (no es propietario físico), existen consideraciones legales y técnicas: siempre deben revisarse las **reglas de compromiso** y la lista de «servicios permitidos» del proveedor.

![[ed5-p45-vulnerabilidades-cloud-shared-responsibility.png]]
Diagrama de vectores de ataque en la nube sobre el [[Modelo de responsabilidad compartida]]: acceso de atacantes a la consola de gestión cloud, robo de [[API Key|API keys]] expuestas en repositorios públicos de GitHub, *phishing* de credenciales de administración del pipeline [[CI-CD]] (desplegando apps comprometidas), compromiso de nuevas instancias VM/servidor y exposición de datos y aplicaciones del cliente.
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=45]] (diapositiva 45).

#### Vulnerabilidades frecuentes que comprometen una cuenta cloud (p. 46)
- **[[API]] inseguras:** mal uso de [[Métodos HTTP]] como `PUT`, `POST` y `DELETE` (puede permitir subir *malware* o borrar datos).
- **Errores de configuración del servidor:** permisos incorrectos, falta de cifrado y mala separación entre datos públicos y privados.
- **Credenciales débiles:** reutilización y contraseñas predecibles vulnerables a fuerza bruta.
- **Software obsoleto:** vulnerabilidades críticas conocidas sin parchear.
- **Prácticas de *coding* inseguras:** fallas como SQLi, XSS y CSRF (asociadas al OWASP Top 10).

#### Enlaces de «reglas de compromiso» citados en el PDF (p. 47)
- AWS: `https://aws.amazon.com/security/penetration-testing/`
- Azure: `https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement?rtc=1`
- Google Cloud Platform: `https://support.google.com/cloud/answer/6262505?hl=en`
- Oracle Cloud: `https://docs.oracle.com/en-us/iaas/Content/Security/Concepts/security_testing-policy.htm`

### 10. Conclusión y hoja de ruta (pp. 48–50)
![[ed5-p49-ideal-cloud-security-roadmap.png]]
Hoja de ruta *Ideal Cloud Security Roadmap* de seis pasos: (1) **Inventario** de cuentas y puntos de contacto; (2) **Acceso IAM seguro** ([[IAM (Gestión de Identidad y Acceso)|IAM]]); (3) **Reducir la superficie de ataque** mediante procesos de [[GRC]]; (4) **Redes seguras** ([[Cloud Networking Security]]); (5) **Prepararse para incidentes** limitando el radio de exposición ([[Incident Response (IR)]]); y (6) **Conclusión** (alcanzar un alto grado de seguridad en el entorno cloud).
Fuente: [[ED5-Hackademy - Cloud Security Fundamentals.pptx.pdf#page=49]] (diapositiva 49).

La presentación cierra con la frase: *«No hay nube, es solo la computadora de otra persona»* *(p. 50)*.

> [!note] Agregado por el agente
> **Erratas y detalles menores detectados en el PDF original:**
> - p. 6: `RECAPT - ENTORNOS CLOUDS` (en lugar de *RECAP*).
> - p. 12: frase incompleta «permitiendo así las aplicaciones» (falta un verbo como *probar* o *ejecutar*).
> - p. 14 (imagen): `Compilance` en lugar de *Compliance*.
> - p. 18: el ícono azul del escudo cubre parcialmente el final de la frase `tarjeta de ID.`.
> - p. 19: `ACCESSO` (también `GDS ECOSYSTEM` residual del gráfico de terceros); p. 20: `DESAFIOS`; p. 30: `CUALES`, `America del Norte`.
> - p. 24: la tríada CIA figura como *Confidencialidad, Integridad y Accesibilidad* (el término habitual es **Disponibilidad**).
> - p. 42: `en la cara de contención` (traducción literal de *face/phase* → *fase de contención*).
> - p. 51: el correo del docente figura como `ericbaderrama@gmail.com` (falta la `l` de *Balderrama*).
> - Metadatos del PDF: contiene también dos enlaces embebidos a `docs.google.com/file/...` (no vinculados a texto visible en la revisión rápida).

## Preguntas de repaso
> [!question]- ¿Qué tres aspectos diferencian la respuesta a incidentes en la nube (IR) del enfoque tradicional?
> La **gobernanza**, la **visibilidad** y el **[[Modelo de responsabilidad compartida|modelo de responsabilidad compartida]]** entre proveedor y cliente (p. 41).

> [!question]- ¿Por qué la gestión de la nube no es lo mismo que el *cloud computing*?
> Porque el *cloud computing* provee los servicios, aplicaciones y recursos virtuales («establece las reglas»), mientras que la [[Gestión Cloud]] combina software, automatización, políticas, control y personas para aplicar esas reglas y gobernarlos (p. 25).

> [!question]- ¿Qué diferencia hay entre una región y una zona de disponibilidad en la nube?
> Una región es una ubicación geográfica de centros de datos (impacta en latencia, servicios y costos); una zona de disponibilidad es un centro de datos aislado (o conjunto propio no compartido) dentro de una misma región (p. 28).

> [!question]- ¿Qué debes verificar siempre antes de ejecutar un pentest sobre infraestructura cloud?
> Las **reglas de compromiso** y la lista de «servicios permitidos» del proveedor cloud (AWS, Azure, GCP, Oracle, etc.), ya que la infraestructura pertenece al proveedor y existen restricciones legales y técnicas (pp. 44 y 47).

> [!question]- ¿Cuáles son los cinco primeros pasos operativos del *Ideal Cloud Security Roadmap*?
> (1) Inventario de cuentas y puntos de contacto, (2) acceso [[IAM (Gestión de Identidad y Acceso)|IAM]] seguro, (3) reducción de la superficie de ataque con procesos de [[GRC]], (4) redes seguras y (5) preparación para incidentes para limitar su radio de exposición (p. 49).
