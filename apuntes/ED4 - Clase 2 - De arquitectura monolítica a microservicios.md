---
tipo: apunte
materia: Seguridad en APIs
fuente: "[[2.- De arquitectura monolítica a microservicios.pdf]]"
---
# ED4 — Clase 2: De arquitectura monolítica a microservicios

Docente: **Arsenio Aguirre** — *DevSecOps Cloud Security* ([[2.- De arquitectura monolítica a microservicios.pdf#page=1|diapositiva 1]]).

## Ideas principales

- Una [[Arquitectura monolítica]] agrupa todos los módulos en una sola base de código y con llamadas locales: es simple al inicio, pero si falla un módulo falla toda la aplicación y cualquier cambio obliga a redesplegarla entera.
- Los [[Microservicios]] dividen el *backend* en servicios pequeños y aislados orientados al servicio de negocio que brindan, comunicados de forma remota (por ejemplo, vía HTTP/JSON) a través de un [[API Gateway]].
- [[Docker]] empaqueta cada servicio en un [[Contenedor]] portable y estandarizado que comparte el sistema operativo del host, a diferencia de una [[Máquina Virtual]], que requiere un sistema operativo invitado (*Guest OS*) completo por instancia.

## Desarrollo

### 1. ¿Qué son los microservicios?

Según la diapositiva 3 ([[2.- De arquitectura monolítica a microservicios.pdf#page=3|diapositiva 3]]), los [[Microservicios]] se definen como:

- Arquitecturas del lado del servidor, conocidas como *backend*.
- Destinadas a aplicaciones grandes y complejas.
- Aplicación administrada en pequeñas partes llamadas servicios.
- No se caracterizan por la tecnología que usan, sino por el servicio que brindan.

Fuente citada en la diapositiva: `https://www.clubdetecnologia.net/blog/2017/retos-para-la-adopcion-de-microservicios/`.

### 2. Arquitectura monolítica

Características de una [[Arquitectura monolítica]] ([[2.- De arquitectura monolítica a microservicios.pdf#page=4|diapositivas 4–5]]):

- Los módulos (compras, ventas, clientes, etc.) están desplegados en una **base de código única**.
- Todas las llamadas a métodos o funciones son **locales**.
- Todos los módulos están funcionando siempre: si falla uno, falla todo.
- Toda la aplicación comparte los mismos recursos de hardware. *(En el slide: «Todo la aplicación».)*
- Los cambios afectan a toda la aplicación y obligan a un **redespliegue** completo.
- Son fáciles de desarrollar al principio, pero difíciles de mantener a medida que la aplicación crece. *(En el slide: «difícil de mantener».)*
- Requieren recursos (personas) que conozcan la misma tecnología.

![[ed4-c2-p06-arquitectura-monolitica-1.png]]
Diagrama de [[Arquitectura monolítica]] clásica con renderizado en servidor: los usuarios acceden al cliente web, un balanceador de carga distribuye tráfico HTML entre varias instancias idénticas de servidores web (todos con los mismos módulos: *Usuarios*, *Pagos*, *Compras* y *Transferencias*) que comparten una única base de datos. Fuente: [[2.- De arquitectura monolítica a microservicios.pdf#page=6]] (diapositiva 6).

![[ed4-c2-p07-arquitectura-monolitica-2.png]]
Variante de [[Arquitectura monolítica]] con *frontend* desacoplado (*Cliente web - CDN* que sirve HTML y *frameworks* SPA como Angular, React o Vue): el balanceador de carga ahora envía peticiones JSON hacia la capa de servidores de aplicaciones, pero el *backend* sigue conteniendo todos los módulos juntos y compartiendo una única base de datos. Fuente: [[2.- De arquitectura monolítica a microservicios.pdf#page=7]] (diapositiva 7).

### 3. Arquitectura con microservicios

Características ([[2.- De arquitectura monolítica a microservicios.pdf#page=8|diapositiva 8]]):

- Los módulos están **aislados entre sí**, como si fueran aplicaciones independientes.
- Los módulos o funciones se comunican de manera **remota (HTTP)**, no mediante llamadas locales.
- Se pueden desactivar módulos sin impactar en la totalidad de la aplicación.
- Cada módulo puede tener asignado su propio recurso de hardware.
- Los cambios impactan solo al módulo que interviene.

Beneficios destacados ([[2.- De arquitectura monolítica a microservicios.pdf#page=9|diapositiva 9]]):

- **Agilidad**
- **Desarrollo continuo** *(en el slide escrito «Desarrollo contínuo», con tilde incorrecta)*
- **Escalabilidad**
- **Multilenguaje**
- **Debug** (depuración más acotada al servicio)

> [!note] Agregado por el agente
> El *desarrollo continuo* en arquitecturas de microservicios se apoya habitualmente en prácticas de [[CI-CD]] ([[Integración Continua]], [[Entrega Continua]] y [[Despliegue Continuo]]) y en cultura [[DevSecOps]] para automatizar pruebas, escaneos de seguridad y despliegues independientes por servicio.

![[ed4-c2-p10-arquitectura-microservicios.png]]
Diagrama de arquitectura de [[Microservicios]]: el cliente web en CDN envía solicitudes hacia un [[API Gateway]], que enruta tráfico JSON a cada servicio independiente (*Usuarios* en JS, *Pagos* en Python, *Compras* en .NET, *Transferencias* en Java). Los servicios se comunican entre sí vía HTTP (flechas azules bidireccionales) y cada uno cuenta con su propia base de datos. En el dibujo también aparecen flechas extra de *Pagos* y *Compras* hacia bases de datos vecinas (*Usuarios* y *Transferencias* respectivamente). Fuente: [[2.- De arquitectura monolítica a microservicios.pdf#page=10]] (diapositiva 10).

> [!note] Agregado por el agente
> En el diagrama original, los íconos de tecnología muestran JS (Usuarios), Python (Pagos), .NET (Compras) y Java (Transferencias) para ilustrar el carácter **multilenguaje** de los microservicios. Como buena práctica de aislamiento, suele evitarse compartir bases de datos directamente entre servicios (las flechas cruzadas que se ven en el diagrama); en su lugar, se recomienda acceder a datos ajenos mediante la [[API]] del servicio dueño.

### 4. Docker y contenedores

[[Docker]] es una plataforma de software que ([[2.- De arquitectura monolítica a microservicios.pdf#page=11|diapositiva 11]]):

- Permite crear, probar e implementar aplicaciones rápidamente.
- Empaqueta software en unidades estandarizadas llamadas **contenedores** ([[Contenedor]]).
- Proporciona una manera estándar de ejecutar el código de las aplicaciones.
- Proporciona portabilidad para compartir el código sin dependencia del sistema operativo.

![[ed4-c2-p12-vm-vs-containers.png]]
Comparación entre [[Máquina Virtual|VMs]] y [[Contenedor|Containers]]: en las máquinas virtuales, sobre el *Host Operating System* corre un *Hypervisor* y cada app incluye su propio *Guest OS* completo además de *Bins/Libs*; en los contenedores, sobre el *Operating System* corre *Docker Engine* y las apps comparten el sistema operativo del host, empaquetando únicamente sus binarios/librerías (*Bins/Libs*) y el código de aplicación. Fuente: [[2.- De arquitectura monolítica a microservicios.pdf#page=12]] (diapositiva 12). URL citada en el slide: `https://www.oracle.com/ar/cloud-native/container-registry/what-is-docker/`.

![[ed4-c2-p13-creacion-contenedor-docker.png]]
Flujo de creación de un [[Contenedor]] con [[Docker]]: a partir de un archivo `Dockerfile` se ejecuta el paso `BUILD` para generar una imagen (`Docker Image`), y luego el paso `RUN` para instanciarla y ejecutarla como un contenedor (`Docker Container`). Fuente: [[2.- De arquitectura monolítica a microservicios.pdf#page=13]] (diapositiva 13). URL citada en el slide: `https://profile.es/blog/que_es_docker/`.

![[ed4-c2-p14-microservicios-con-docker.png]]
Arquitectura de [[Microservicios]] contenerizada con [[Docker]]: tanto el [[API Gateway]] como cada uno de los microservicios (*Usuarios*, *Pagos*, *Compras*, *Transferencias*) se ejecutan como contenedores independientes, manteniendo el mismo esquema de comunicación JSON/HTTP y bases de datos de la diapositiva 10. Fuente: [[2.- De arquitectura monolítica a microservicios.pdf#page=14]] (diapositiva 14).

### 5. Demo mencionada

La diapositiva 15 anuncia una **«Demo microservicio en docker»** ([[2.- De arquitectura monolítica a microservicios.pdf#page=15|diapositiva 15]]). El material PDF no incluye capturas ni código de esta demostración.

## Comparación rápida: monolito vs. microservicios

| Aspecto | [[Arquitectura monolítica]] | [[Microservicios]] |
|---|---|---|
| Base de código | Única para todos los módulos | Aislada por servicio |
| Comunicación | Llamadas locales | Remota (HTTP / JSON) |
| Aislamiento ante fallas | Si falla un módulo, falla toda la app | Se pueden desactivar módulos sin afectar el resto |
| Hardware | Recursos compartidos por toda la app | Recursos propios por servicio |
| Despliegue de cambios | Redespliegue completo | Solo el módulo modificado |
| Tecnologías | Misma tecnología en todo el equipo | Multilenguaje |

*(Tabla sintetizada a partir de [[2.- De arquitectura monolítica a microservicios.pdf#page=4|diapositivas 4–5 y 8–9]].)*

## Preguntas de repaso

> [!question]- ¿Cuál es la principal diferencia entre cómo se comunican los módulos en un monolito frente a una arquitectura de microservicios?
> En una [[Arquitectura monolítica]] las llamadas a métodos y funciones son locales dentro de una misma base de código. En [[Microservicios]], los módulos están aislados y se comunican de manera remota (por ejemplo, mediante HTTP) ([[2.- De arquitectura monolítica a microservicios.pdf#page=4|diapositivas 4 y 8]]).

> [!question]- ¿Por qué se dice que los microservicios no se definen por la tecnología sino por el servicio que brindan?
> Porque cada servicio puede estar implementado en un lenguaje diferente (propiedad *multilenguaje*: en el diagrama aparecen JS, Python, .NET y Java); lo que delimita al microservicio es la función o capacidad de negocio que ofrece ([[2.- De arquitectura monolítica a microservicios.pdf#page=3|diapositivas 3, 9 y 10]]).

> [!question]- ¿En qué se diferencia arquitectónicamente un contenedor de una máquina virtual?
> En una [[Máquina Virtual]] existe un *Hypervisor* y cada aplicación incluye su propio sistema operativo invitado (*Guest OS*), mientras que en un [[Contenedor]] con [[Docker]] el *Docker Engine* corre sobre el SO del host y cada contenedor empaqueta solo la aplicación y sus *Bins/Libs* ([[2.- De arquitectura monolítica a microservicios.pdf#page=12|diapositiva 12]]).

> [!question]- ¿Qué tres etapas muestra el flujo de creación de un contenedor Docker?
> `Dockerfile` → `BUILD` → `Docker Image` → `RUN` → `Docker Container` ([[2.- De arquitectura monolítica a microservicios.pdf#page=13|diapositiva 13]]).
