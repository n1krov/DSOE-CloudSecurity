---
tipo: apunte
materia: Kubernetes y Docker
fuente: "[[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf]]"
---
# ED2 - Parte 1 - Docker y Contenedores

*Cobertura: diapositivas 1–38 de [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf]].*

## Ideas principales

- Un [[Contenedor]] empaqueta una aplicación junto con todas sus dependencias en un formato estándar para distribuirla y ejecutarla de forma consistente en distintos entornos (Linux, Windows y macOS).
- A diferencia de una [[Máquina Virtual|máquina virtual]] tradicional (que virtualiza un sistema operativo completo sobre un hipervisor), los contenedores comparten el kernel del host mediante virtualización a nivel de sistema operativo, resultando más livianos, rápidos y portables.
- [[Docker]] se compone de un cliente CLI (`docker`), un demonio/motor local ([[Docker Engine]]) que gestiona imágenes y contenedores, y un registro remoto ([[Docker Registry]], como [[Docker Hub]]) donde se almacenan y versionan imágenes mediante *tags*.
- Una [[Imagen de Docker]] es inmutable y sirve de plantilla; el contenedor es la instancia en ejecución creada a partir de ella.
- Cuando se gestionan múltiples contenedores en varios servidores se necesita un [[Orquestador de contenedores]], siendo [[Kubernetes]] el estándar *de facto*.

## Desarrollo

### 1. Presentación, temarios y laboratorios del curso

El módulo *Training de Kubernetes con Docker* organiza el recorrido en cuatro grandes bloques (`p. 1–5`):

- **Temario de Contenedores y Docker** (`p. 2`): contenedores (Linux y Windows), servicios de red y línea de comandos, imágenes de Docker, [[Docker Registry]], [[Docker Hub]], [[Docker Engine]] y [[Docker Client]].
- **Laboratorios de Contenedores** (`p. 3`):
  1. Servidor web en un contenedor
  2. Orquestadores de contenedores
  3. Explorando Pods - Teoría y aplicación
  4. ReplicaSets - Réplicas en tus Pods
  5. Deployments - Rollouts & Rollbacks
  6. Services & Endpoints - Kubernetes Service Discovery
  7. Golang, JavaScript y Kubernetes - Despliegue de app
  8. Namespaces & Context
- **Temario de Kubernetes** (`p. 4`): [[Arquitectura de Kubernetes]], cliente de Kubernetes (`kubectl`), Kubernetes en local ([[Minikube]], instalación con Docker o VirtualBox) y Kubernetes en producción (AWS e instalación en VM).
- **Más conceptos** (`p. 5`): [[Pod]], [[Deployment]], [[Service (Kubernetes)|Servicio]], deployments avanzados, `LoadBalancer`, tipos de servicios, múltiples réplicas, [[Ingress]], [[Labels y Selectors|etiquetas]], aplicaciones con varios servicios, [[Volumes (Kubernetes)|volúmenes]], [[PersistentVolume]], autoescalado y *cluster autoscaling*.

*Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=1]] a [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=5]].*

### 2. ¿Qué es un contenedor y qué es Docker?

Los **contenedores** permiten empaquetar, distribuir y ejecutar servicios de red en un formato estándar con todas sus dependencias incluidas (`p. 7`). Aunque existen otras tecnologías de contenedores, [[Docker]] es la más popular: nació para Linux, cuenta con herramientas de desarrollo para Windows y macOS, y dispone de un repositorio público de imágenes (`https://www.docker.com/`) (`p. 8`).

Entre las características destacadas (`p. 11–12`):

- **Portabilidad**: las aplicaciones empaquetadas con sus dependencias se ejecutan en cualquier entorno (Linux, Windows o macOS) donde esté instalado Docker, descargándose automáticamente si no están disponibles en local.
- **Tipos de aplicaciones habituales**:
  - *Servicios de red*: servidores web, bases de datos, colas de mensajes, cachés, etc.
  - *Herramientas de línea de comandos*: compiladores, conversores de vídeo, generadores de informes, etc.

#### Sistemas operativos soportados (`p. 13`)

| Tipo | Características según el material |
| --- | --- |
| **Contenedores Linux** | Más usados y maduros. En Linux corren directamente sobre el kernel del host; en Windows y macOS corren dentro de una máquina virtual gestionada por Docker. |
| **Contenedores Windows** | Menos usados y menos maduros. Solo se ejecutan en Windows Server. |

### 3. Virtualización tradicional vs. virtualización basada en contenedores

En el modelo tradicional de aplicaciones directamente sobre el host (*The old way*), las aplicaciones comparten librerías del sistema operativo y dependen del gestor de paquetes, lo que resulta pesado y poco portable. Con contenedores (*The new way*), cada aplicación empaqueta sus propias librerías sobre un kernel compartido (*OS-level virtualization*), volviéndola pequeña, rápida y portable (`p. 10`).

Al comparar contenedores frente a una [[Máquina Virtual|máquina virtual]] con hipervisor:
- En contenedores: `App + Bins/Libs` → [[Docker Engine]] → `OS` → `Physical Server`.
- En virtualización tradicional: cada VM incluye un sistema operativo invitado completo (`OS`) sobre el `Hypervisor` → `Physical Server` (y eventualmente puede ejecutar Docker Engine dentro de la propia VM).

![[ed2-p010-vm-vs-contenedores.png]]
Comparativa entre despliegue tradicional sobre el host vs. contenedores (izquierda) y pila de contenedores sobre un único [[Docker Engine]] vs. máquinas virtuales con [[Máquina Virtual|hipervisor]] y múltiples sistemas operativos invitados (derecha).
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=10]] (diapositiva 10).

### 4. Arquitectura de Docker

La arquitectura cliente-servidor de [[Docker]] se compone de tres piezas principales (`p. 14–19`):

![[ed2-p014-arquitectura-docker.png]]
Arquitectura de [[Docker]]: el cliente CLI (`docker build`, `docker pull`, `docker run`) se comunica con el `Docker daemon` dentro del `DOCKER_HOST`, que gestiona los [[Contenedor|contenedores]] y las [[Imagen de Docker|imágenes]] locales, obteniéndolas o publicándolas en un [[Docker Registry]] remoto.
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=14]] (diapositiva 14).

> [!note] Agregado por el agente
> En el diagrama de la diapositiva 14 aparece el comando `docker build`, que en el flujo habitual de Docker construye una [[Imagen de Docker]] a partir de un [[Dockerfile]] (archivo declarativo de instrucciones). La presentación no desarrolla la sintaxis de `Dockerfile` en estas diapositivas.

- **[[Docker Client]] (`p. 19`)**: interfaz de línea de comandos (CLI) que se instala junto con Docker para controlar el Docker Engine.
- **[[Docker Engine]] (`p. 18`)**: servicio local (*daemon*) encargado de gestionar imágenes (descarga, creación, subida) y contenedores (arranque, parada). Puede controlarse mediante el cliente CLI o vía API REST.
- **[[Docker Registry]] (`p. 15`)**: servicio remoto para subir y descargar imágenes. Cada repositorio agrupa distintas versiones de una misma imagen identificadas mediante **tags** (de forma análoga a un repositorio Git). Puede ser público (como [[Docker Hub]]) o privado.
- **[[Docker Hub]] (`p. 16, 24`)**: registro público y gratuito (`https://hub.docker.com`). Algunos repositorios oficiales mostrados en el material: MySQL, MongoDB, PostgreSQL, Rails, Ruby, Java, WordPress, Redis, Nginx, Node, Ubuntu, Debian y CentOS.
- **[[Contenedor]] e [[Imagen de Docker]] (`p. 17, 22`)**: el contenedor representa la aplicación en ejecución y se crea a partir de una imagen descargada localmente (si no existe en local, Docker la descarga automáticamente desde el registry). Si la aplicación escribe un fichero, queda dentro del contenedor y no modifica la imagen original. Un contenedor puede arrancarse, pausarse y pararse.

### 5. Primeros pasos y laboratorio con Docker

#### Ejecutar `hello-world` (`p. 20–22`)

```bash
docker run hello-world
```

- La primera vez que se ejecuta, Docker no encuentra la imagen `hello-world:latest` en local, la descarga desde `library/hello-world` en [[Docker Hub]], muestra su *digest* SHA-256 y ejecuta el contenedor (`Hello from Docker.`) (`p. 20`).
- La segunda vez, Docker reutiliza la imagen ya descargada en local sin volver a bajarla (`p. 21`).

> [!note] Agregado por el agente
> La diapositiva 21 contiene un error de redacción en el recuadro verde: dice *"La segunda vez se usa la vez la imagen se descarga"*. El sentido correcto es que la segunda vez se reutiliza la imagen ya descargada en local.

#### Requisitos previos de los laboratorios (`p. 23`)

- Instalar Docker en Windows o Linux (con la guía de instalación correspondiente).
- Instalar Docker Compose (en la diapositiva figura escrito como *"Docker Composer"*).
- Crear una cuenta en [[Docker Hub]] (`https://hub.docker.com`).

> [!note] Agregado por el agente
> El título de la diapositiva 23 contiene los errores tipográficos *"Comenzemos los Labotarios!"* (por *"¡Comencemos los laboratorios!"*) y *"Docker Composer"* (el nombre correcto de la herramienta es **Docker Compose**).

#### Laboratorio: servidor web en un contenedor (`p. 25–33`)

Las diapositivas 25 y 26 muestran (duplicadas) el comando para levantar un sitio web estático con Nginx:

```bash
docker run --name static-site \
  -e AUTHOR="Your Name" -d \
  -p 9000:80 seqvence/static-site
```

Desglose de parámetros (`p. 27–29`):
- `--name static-site`: asigna un nombre legible al contenedor (`p. 27`).
- `-e AUTHOR="Your Name"`: pasa variables de entorno a la aplicación dentro del contenedor (`p. 28`).
- `-d`: ejecuta el contenedor en segundo plano (*detached*).
- `-p 9000:80`: conecta el puerto `9000` del host con el puerto `80` del contenedor (`p. 29`).

Para comprobar el servicio (`p. 30`), se abre `http://127.0.0.1:9000` en el navegador (*"Hello Your Name! This is being served from a docker container running Nginx."*).

Comandos básicos de ciclo de vida y depuración (`p. 31–33`):

```bash
# Listar contenedores en ejecución (muestra CONTAINER ID y STATUS)
docker ps

# Consultar la salida estándar (stdout) de un contenedor en segundo plano
docker logs static-site

# Detener y eliminar un contenedor parado junto con sus ficheros
docker stop a7a0e504ca3e
docker rm a7a0e504ca3e
```

### 6. Orquestadores de contenedores (`p. 34–38`)

Cuando una aplicación crece más allá de un único contenedor o servidor, aparecen necesidades operativas que un motor de contenedores aislado no resuelve (`p. 35`):
- Asistencia en el despliegue y la actualización de versiones.
- Reinicio automático y resiliencia ante fallos.
- Escalabilidad cuando la carga aumenta.
- *Multitenancy* (aislamiento de múltiples aplicaciones o clientes).
- Gestión de configuraciones y secretos.
- Monitorización.

Un **[[Orquestador de contenedores]]** (`p. 36`) permite:
- Desplegar servicios basados en contenedores sobre un clúster de nodos.
- Controlar todo el clúster de forma uniforme.
- Tratar varios contenedores como una única unidad lógica (aplicación).
- Ejecutar múltiples aplicaciones en el mismo clúster sin interferencias entre ellas.

Orquestadores destacados en la diapositiva 37:
- **HashiCorp Nomad**
- **Apache Mesos**
- **[[Kubernetes]]**
- **[[Docker Swarm]]**

**[[Kubernetes]]** (`p. 38`) fue desarrollado originalmente por Google (basado en su sistema interno *Borg*), es una tecnología muy madura y ampliamente usada en producción, y está albergado en la *Cloud Native Computing Foundation* (CNCF). Referencias del material: `http://kubernetes.io/` y `https://www.cncf.io/`.

> [!note] Agregado por el agente
> La diapositiva 38 escribe *"Cloud Native Computing Fundation"* (por **Foundation**) y la diapositiva 16 escribe *"DocekerHub"* (por **Docker Hub**). En el contexto de arquitecturas modernas, los contenedores y orquestadores facilitan el despliegue de [[Microservicios]] frente a una [[Arquitectura monolítica]], así como la automatización en pipelines de [[CI-CD]] y prácticas [[DevSecOps]]; estos últimos temas no se desarrollan en ED2.

## Preguntas de repaso

> [!question]- ¿Qué diferencia arquitectónica clave existe entre un contenedor Docker y una máquina virtual tradicional?
> La máquina virtual ejecuta un sistema operativo invitado completo sobre un hipervisor, mientras que los contenedores comparten el kernel del sistema operativo del host mediante virtualización a nivel de SO y solo empaquetan la aplicación con sus binarios y librerías, haciéndolos más livianos, rápidos y portables (`p. 10`).

> [!question]- ¿Qué ocurre cuando se ejecuta `docker run hello-world` por primera vez y qué cambia en la segunda ejecución?
> En la primera ejecución, al no existir la imagen `hello-world:latest` en local, Docker la descarga automáticamente desde Docker Hub y ejecuta el contenedor. En la segunda ejecución reutiliza la imagen ya descargada en local (`p. 20–21`).

> [!question]- Si una aplicación dentro de un contenedor escribe un archivo en disco, ¿se modifica la imagen original?
> No. La escritura ocurre dentro de la instancia del contenedor y no altera la imagen base (`p. 17`).

> [!question]- ¿Qué hace cada flag del comando `docker run --name static-site -e AUTHOR="Your Name" -d -p 9000:80 seqvence/static-site`?
> `--name` asigna el nombre `static-site` al contenedor, `-e` inyecta la variable de entorno `AUTHOR`, `-d` lo ejecuta en segundo plano y `-p 9000:80` mapea el puerto 9000 del host al puerto 80 del contenedor (`p. 25–29`).

> [!question]- ¿Qué problemas resuelven los orquestadores de contenedores y qué ejemplos menciona el material?
> Resuelven despliegue y actualización, reinicio y resiliencia, escalabilidad, *multitenancy*, gestión de configuraciones y secretos, y monitorización sobre un clúster de nodos. El material muestra HashiCorp Nomad, Apache Mesos, Kubernetes y Docker Swarm (`p. 35–37`).
