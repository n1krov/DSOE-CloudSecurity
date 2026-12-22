---
tipo: apunte
materia: Seguridad en APIs
fuente: "[[5.- Autenticación en APIs.pdf]]"
---
# ED4 — Clase 5: Autenticación en APIs

Docente: **Arsenio Aguirre** — *DevSecOps Cloud Security* ([[5.- Autenticación en APIs.pdf#page=1|diapositiva 1]]).

## Ideas principales

- La [[Autenticación]] identifica a los usuarios o servicios consumidores mediante factores: algo que se conoce (contraseña), algo que se es (biometría) o algo que se tiene (token). Combinar dos forma autenticación multifactor (MFA), y la tendencia actual es *passwordless*.
- En aplicaciones con [[Backend for Frontend (BFF)]] y [[API Gateway]], las sesiones pueden manejarse con *cookies* (`HttpOnly` en web) o delegarse mediante tokens `Authorization: Bearer access_token` (tanto en **B2C** como en **B2B**), idealmente delegando el servicio de autorización en un [[Proveedor de Identidad (IdP)]].
- Un [[Proveedor de Identidad (IdP)]] habilita [[Identidad federada]] y [[Single Sign-On (SSO)]], que se implementa principalmente con **[[SAML]]** (esquema XML, entorno corporativo/SaaS) o **[[OpenID Connect]]** (construido sobre [[OAuth 2.0]], usa [[JWT]] `id_token`, y sirve de base para [[Social Login]]).

## Desarrollo

### 1. ¿Qué es autenticación?

Según la diapositiva 3 ([[5.- Autenticación en APIs.pdf#page=3|diapositiva 3]]):

- Es el proceso de **identificar** a los usuarios o consumidores que quieren acceder a los servicios.
- Factores habituales:
  - Algo que **conoce** (*passwords*).
  - Algo que **es** (biometría). *(En el slide escrito «algo que és».)*
  - Algo que **tiene** (token).
- La tendencia en el proceso de autenticación es el esquema **passwordless**.
- La combinación de dos métodos se denomina **multi-factor de autenticación** (MFA).
- Compartir la sesión desde la app móvil hacia el navegador presenta desafíos técnicos; se recomienda usar el **mismo proceso de autenticación** entre la aplicación web y la móvil para poder compartirla.

#### Uso de cookies frente a HTTP sin estado

Como el protocolo HTTP no maneja estados (*stateless*), la información de la *cookie* debe viajar en cada *request* al *backend* para evitar re-autenticar al usuario en cada solicitud ([[5.- Autenticación en APIs.pdf#page=4|diapositiva 4]]).

![[ed4-c5-p04-cookie-sesion-bff.png]]
Esquema de manejo de sesión con *cookies* sobre arquitectura [[Backend for Frontend (BFF)]]: los clientes Android, iOS y Web (CDN) envían la *cookie* (marcada como **`httpOnly`** en web) hacia el `API Gateway BFF`. Los BFF de *Login* delegan en el microservicio *Login*, que consulta el *hash del password* en la base de datos. El candado en *BFF Home Web* representa un *endpoint* protegido. Fuente: [[5.- Autenticación en APIs.pdf#page=4]] (diapositiva 4).

### 2. Arquitecturas de autenticación: B2C, B2B y delegación al IdP

En los tres escenarios, el cliente o servicio consumidor envía cada petición con la cabecera `Authorization: Bearer access_token`. Cuando el **servicio de autorización es propio** (B2C y B2B), la organización debe responsabilizarse de ([[5.- Autenticación en APIs.pdf#page=5|diapositivas 5–6]]):

- Elegir los algoritmos correctos.
- Validar la longitud de la clave.
- Gestionar de manera segura las claves.
- Seleccionar bibliotecas adecuadas.
- *Testing*.
- *Logging*, monitoreo, etc.

![[ed4-c5-p05-autenticacion-b2c.png]]
**Autenticación B2C** (*Business to Consumer*): usuarios finales desde Android, iOS o Web acceden al `API Gateway BFF` (con `httpOnly` señalado en el cliente web) y envían `Authorization: Bearer access_token`. *BFF Login Android/iOS/Web* atienden la autenticación contra el microservicio *Login*, y *BFF Home Web* (con candado) protege el acceso a *Home*. Fuente: [[5.- Autenticación en APIs.pdf#page=5]] (diapositiva 5).

![[ed4-c5-p06-autenticacion-b2b.png]]
**Autenticación B2B** (*Business to Business*): servicios consumidores (*Consumer 1, 2 y 3*) se comunican con el `API Gateway BFF` usando `Authorization: Bearer access_token` para consumir *BFF Login*, *BFF Cards* y *BFF Merchants* (estos dos últimos marcados con candado). *(Nota del diagrama: la flecha debajo de `BFF Merchants` apunta a un microservicio de negocio etiquetado `Home`, probablemente por reutilización de la plantilla gráfica.)* Fuente: [[5.- Autenticación en APIs.pdf#page=6]] (diapositiva 6).

![[ed4-c5-p07-delegar-servidor-autorizacion.png]]
**Delegar el servidor de autorización:** se extrae la responsabilidad de autenticar a un [[Proveedor de Identidad (IdP)]] dedicado ubicado antes del `API Gateway BFF`. Los clientes obtienen el token en el IdP y luego consumen los servicios protegidos (*BFF Home Web* y *BFF Payments*, ambos con candado) enviando `Authorization: Bearer access_token`. Fuente: [[5.- Autenticación en APIs.pdf#page=7]] (diapositiva 7).

### 3. Proveedor de Identidad (IdP)

Características de un [[Proveedor de Identidad (IdP)]] ([[5.- Autenticación en APIs.pdf#page=8|diapositiva 8]]):

- Servicio que verifica y valida la identidad de los usuarios. *(En el slide: «Es una servicio».)*
- Provee experiencia [[Single Sign-On (SSO)]] para aplicaciones web y móviles.
- Almacena información relacionada con la identidad de los usuarios.
- Permite extender la autenticación a aplicaciones en la nube cuando las identidades viven en un ambiente *on-premise*.
- Habilita **[[Identidad federada]]**: una única identidad usada en múltiples aplicaciones.
- Provee un **registro centralizado** de todos los eventos de *login* de los usuarios.

### 4. Single Sign-On (SSO)

El [[Single Sign-On (SSO)]] ([[5.- Autenticación en APIs.pdf#page=9|diapositiva 9]]):

- Centraliza las pantallas de *login* de acceso a las aplicaciones en una única pantalla.
- Los usuarios ingresan sus credenciales una única vez.
- Muy utilizado en aplicaciones SaaS para autenticar con credenciales corporativas.
- Permite propagar propiedades adicionales del usuario requeridas por las aplicaciones.
- Protocolos de autenticación mencionados: **[[SAML]]** y **[[OpenID Connect|OpenID]]**.

### 5. SAML (Security Assertion Markup Language)

Características ([[5.- Autenticación en APIs.pdf#page=10|diapositiva 10]]):

- Liberado en **2005**.
- Estándar abierto para el intercambio seguro de datos de autenticación.
- Define un esquema **XML** para el intercambio de información.
- Soporta **cifrado y firmado** de la información.
- Define **3 roles**:
  - **Principal**: usuario que quiere acceder a una aplicación.
  - **Proveedor de servicios (SP)**: aplicación a la que acceden los usuarios. *(En el slide: «aplicación que acceden los usuarios».)*
  - **Proveedor de identidad (IdP)**: servicio de autenticación.

![[ed4-c5-p11-diagrama-saml.png]]
Flujo [[SAML]] entre *Proveedor de servicios*, *Browser* y *Proveedor de Identidad*: (1) el usuario accede a la aplicación; (2) el SP redirige al IdP enviando el **`SAML Request`**; (3) el IdP solicita credenciales al usuario; (4) el usuario envía credenciales al IdP; (5) el IdP redirige al SP enviando el **`SAML Response`**; (6) el SP provee acceso a la aplicación. Fuente: [[5.- Autenticación en APIs.pdf#page=11]] (diapositiva 11).

![[ed4-c5-p12-saml-request.png]]
Captura real (con IDs de *tenant* difuminados) de un **`SAML Request`** (`<saml2p:AuthnRequest>`): incluye `AssertionConsumerServiceURL` (hacia AWS `us-east-1.signin.aws.amazon.com/platform/saml/acs/...`), `Destination` (hacia `login.microsoftonline.com/.../saml2`), `ID`, `IssueInstant`, `ProtocolBinding` (`HTTP-POST`), `Version="2.0"`, `<saml2:Issuer>` y `<saml2p:NameIDPolicy>` en formato `emailAddress`. Fuente: [[5.- Autenticación en APIs.pdf#page=12]] (diapositiva 12).

![[ed4-c5-p13-saml-response.png]]
Captura real (con algunos IDs difuminados y borde derecho recortado en la firma) de un **`SAML Response`** (`<samlp:Response>`): emitido por `sts.windows.net/...` con estado `Success`, contiene un `<Assertion>` firmado digitalmente (`<Signature>` con `rsa-sha256` y `<X509Certificate>`), el `<Subject>` con `NameID` (`Arsenio.AGUIRRE@naranja.com`), `<Conditions>` (`NotBefore`, `NotOnOrAfter`, `AudienceRestriction`) y `<AttributeStatement>` propagando `displayname` y `emailaddress`. Fuente: [[5.- Autenticación en APIs.pdf#page=13]] (diapositiva 13).

> [!note] Agregado por el agente
> En la captura de la diapositiva 13 quedó visible sin difuminar el correo corporativo del docente (`Arsenio.AGUIRRE@naranja.com`), mientras que el resto de identificadores de AWS/Azure AD aparecen pixelados. Además, las líneas largas de `<Transform>`, `<SignatureValue>` y `<X509Certificate>` están cortadas en el borde derecho de la captura original.

### 6. OpenID Connect (llamado «OpenID» en las slides)

Características según la diapositiva 14 ([[5.- Autenticación en APIs.pdf#page=14|diapositiva 14]]):

- Protocolo de autenticación construido sobre el *framework* **[[OAuth 2.0|OAuth]]**.
- Usa **[[JWT]]** para entregar tokens tras el proceso de autenticación (`id_token`).
- Permite que aplicaciones de terceras partes verifiquen la identidad de los usuarios.
- En sitios que lo soportan no hace falta un proceso de registro de usuarios propio.
- Usa OAuth para proveer autenticación y autorización a las aplicaciones de confianza.
- Provee distintos tipos de *grants* para diferentes casos de uso.

> [!note] Agregado por el agente
> Las diapositivas se refieren a este protocolo simplemente como **OpenID**, pero al estar construido sobre OAuth 2.0 y emitir `id_token` en formato [[JWT]], se trata técnicamente de **[[OpenID Connect]] (OIDC)** (la evolución moderna de OpenID 2.0).

![[ed4-c5-p15-openid-authorization-code.png]]
Flujo **Authorization Code** de [[OpenID Connect]]: (1) el usuario accede a la app; (2) el SP/Client redirige al IdP/Authorization server; (3) el IdP pide credenciales; (4) el usuario las envía directamente al IdP; (5) el IdP devuelve un **código de autorización**; (6) el Client intercambia el código por un `id_token`; (7) el IdP devuelve el `id_token` al Client *(en la flecha dice «Envía el id_token al usuario» aunque la flecha apunta al Client)*; (8) el Client provee acceso al usuario. Fuente: [[5.- Autenticación en APIs.pdf#page=15]] (diapositiva 15).

![[ed4-c5-p16-openid-ropc.png]]
Flujo **Resource Owner Password Credentials (ROPC)** de [[OpenID Connect]]: (1) el usuario accede a la app; (2) el Client requiere autenticación; (3) el usuario envía sus credenciales **directamente al Client**; (4) el Client reenvía las credenciales al IdP; (5) el IdP devuelve el `id_token` al Client *(etiquetado en el slide como «Envía id_token al usuario»)*; (6) el Client envía el `id_token` hacia el navegador *(etiquetado en el slide como «Envía id_token al cliente»)*. Fuente: [[5.- Autenticación en APIs.pdf#page=16]] (diapositiva 16).

> [!note] Agregado por el agente
> Dos aclaraciones importantes sobre la diapositiva 16:
> 1. Las etiquetas de los pasos 5 y 6 están invertidas/confusas respecto al sentido de las flechas (en el paso 5 el IdP entrega el token al *Client* y en el paso 6 el *Client* responde al *Browser*/usuario).
> 2. En las recomendaciones actuales de seguridad (OAuth 2.1), el flujo **ROPC** está **desaconsejado/deprecado** porque expone la contraseña del usuario a la aplicación cliente e impide mecanismos modernos como MFA o *passwordless*. Se prefiere *Authorization Code* (idealmente con PKCE).

![[ed4-c5-p17-openid-id-token.png]]
Ejemplo de *payload* de un **`id_token`** ([[JWT]]) en [[OpenID Connect]] (estilo Auth0, con el dominio en `iss` difuminado): incluye *claims* de perfil (`email`, `email_verified`, `nickname`, `name`, `picture`, `updated_at`) y *claims* estándar de token (`iss`, `sub`, `aud`, `iat`, `exp`). Fuente: [[5.- Autenticación en APIs.pdf#page=17]] (diapositiva 17).

Demos anunciadas (sin capturas en el PDF):
- **«Demo OpenID Authorization Code»** ([[5.- Autenticación en APIs.pdf#page=18|diapositiva 18]]).
- **«Demo OpenID Resource Owner Password Credentials»** ([[5.- Autenticación en APIs.pdf#page=19|diapositiva 19]]).

### 7. Social Login

El [[Social Login]] ([[5.- Autenticación en APIs.pdf#page=20|diapositiva 20]]):

- Es una implementación del protocolo [[OpenID Connect|OpenID]].
- Aprovecha la identidad de los usuarios ya creada en una red social.
- Permite brindar acceso mediante un [[Proveedor de Identidad (IdP)]] propio integrado con esos proveedores externos.

![[ed4-c5-p20-social-login.png]]
Ejemplo ilustrativo de pantalla de [[Social Login]] que ofrece iniciar sesión con redes sociales (*Facebook*, *Twitter*, *Google+*) o con usuario y contraseña tradicional. Fuente: [[5.- Autenticación en APIs.pdf#page=20]] (diapositiva 20).

> [!note] Agregado por el agente
> La imagen de la diapositiva 20 es un *mockup* antiguo que incluye el botón **Login with Google+** (servicio discontinuado en 2019; hoy se utiliza *Sign in with Google*).

## Preguntas de repaso

> [!question]- ¿Qué tres factores de autenticación enumera la Clase 5 y qué es MFA?
> Algo que se conoce (contraseña), algo que se es (biometría) y algo que se tiene (token). La combinación de dos métodos constituye autenticación multifactor (MFA) ([[5.- Autenticación en APIs.pdf#page=3|diapositiva 3]]).

> [!question]- ¿Por qué el material sugiere delegar el servidor de autorización en un Proveedor de Identidad (IdP)?
> Porque gestionar un servicio de autorización propio obliga a encargarse de algoritmos, longitudes de clave, gestión segura de claves, bibliotecas, *testing*, *logging* y monitoreo. Un [[Proveedor de Identidad (IdP)]] centraliza la validación, habilita [[Single Sign-On (SSO)]] e [[Identidad federada]] y registra los eventos de *login* ([[5.- Autenticación en APIs.pdf#page=5|diapositivas 5–8]]).

> [!question]- ¿Qué diferencias clave presenta el material entre SAML y OpenID Connect?
> [[SAML]] (2005) usa esquema **XML**, define tres roles (principal, SP, IdP) y es muy común en entornos corporativos/SaaS; [[OpenID Connect]] se construye sobre [[OAuth 2.0]], entrega tokens `id_token` en formato [[JWT]] y habilita casos como [[Social Login]] ([[5.- Autenticación en APIs.pdf#page=10|diapositivas 10, 14 y 20]]).

> [!question]- En OpenID Connect, ¿cuál es la diferencia principal entre *Authorization Code* y *Resource Owner Password Credentials*?
> En *Authorization Code*, el usuario introduce sus credenciales directamente en el [[Proveedor de Identidad (IdP)]] y la aplicación solo recibe un código que luego intercambia por el `id_token`. En *ROPC*, el usuario entrega sus credenciales a la aplicación cliente, que las reenvía al IdP ([[5.- Autenticación en APIs.pdf#page=15|diapositivas 15–16]]).
