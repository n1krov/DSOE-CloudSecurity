---
tipo: apunte
materia: Kubernetes y Docker
fuente: "[[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf]]"
---
# ED2 - Parte 3 - Kubernetes Local y en Producción

*Cobertura: diapositivas 89–111 de [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf]].*

## Ideas principales

- Para desarrollo y aprendizaje local se puede ejecutar [[Kubernetes]] en una máquina personal mediante [[Minikube]] (un solo nodo virtualizado), `kube-spawn` (múltiples nodos) o Docker for Windows y Mac.
- [[Minikube]] ofrece comandos directos para operar el nodo (`minikube ssh`, `minikube dashboard`, `minikube stop`, `minikube delete`) y un *dashboard* web que muestra [[Namespaces (Kubernetes)|namespaces]], nodos y cargas de trabajo.
- En producción, Kubernetes puede consumirse como servicio gestionado en la nube (**[[GKE]]**, **[[EKS]]**, **[[AKS]]**, **Red Hat OpenShift Container Platform**), instalarse sobre infraestructura propia (*bare metal*, OpenStack, VMware) o desplegarse en instancias cloud mediante herramientas como **Heptio** o **[[Kops]]**.
- El curso incluye laboratorios guiados para crear clústeres con **[[Minikube]]**, **[[GKE]]** y **[[AKS]]**, además de ejemplos reales con **[[EKS]]**/AWS (`LoadBalancer`) y Google Cloud Platform.

## Desarrollo

### 1. Kubernetes en local (`p. 89–94, 99`)

Para entornos de desarrollo local existen tres alternativas principales (`p. 89`):
- **[[Minikube]]**: clúster de un único nodo (el más usado en el curso).
- **`kube-spawn`**: entorno local de múltiples nodos.
- **Docker for Windows y Mac**: integración nativa de Kubernetes en Docker Desktop.

#### ¿Qué es Minikube? (`p. 90–91, 93`)
[[Minikube]] es una versión básica de [[Kubernetes]] diseñada para instalarse en una máquina de desarrollo:
- Funciona en Linux, Windows y macOS.
- Crea un único nodo virtualizado (habitualmente con **VirtualBox**, aunque soporta otros hipervisores).
- **Requisitos previos del laboratorio (`p. 90, 93`)**: tener instalado Docker, VirtualBox, Minikube (comprobando su versión) y seguir la guía de instalación guiada de Minikube y Kubernetes de EducacionIT.

#### Comandos esenciales de Minikube (`p. 92`)

```bash
# Conectarse por SSH al nodo virtual de Minikube
minikube ssh

# Abrir el dashboard gráfico web de Kubernetes
minikube dashboard

# Detener el clúster local
minikube stop

# Eliminar el clúster local
minikube delete
```

#### Dashboard web de Kubernetes (`p. 94, 99`)
En las capturas del dashboard local (`192.168.99.100:30000/#!/cluster?namespace=default`) se observan:
- **[[Namespaces (Kubernetes)|Namespaces]] iniciales (`p. 94`)**: `default`, `kube-public` y `kube-system` (todos *Active*).
- **Nodo `minikube` (`p. 94`)**: estado *Ready*, mostrando solicitudes/límites de CPU (`0.815`, 40,75%) y memoria (`160 Mi` requests, `170 Mi` limits).
- **Cargas de trabajo (`p. 99`)**: vista *Overview* del namespace `default` con el estado al 100% de Deployments, Pods y ReplicaSets para `kubernetes-bootcamp` usando la imagen `jocatalin/kubernetes-bootcamp:v1` (1/1 pod en estado *Running* sobre el nodo `minikube`).

### 2. Kubernetes en producción: plataformas gestionadas e infraestructura propia (`p. 95–96, 100`)

En producción, [[Kubernetes]] suele consumirse como servicio gestionado por un proveedor cloud (*managed Kubernetes*) (`p. 95, 100`):

| Proveedor / Plataforma | URL citada en el material |
| --- | --- |
| **Google Cloud — [[GKE]]** | `https://cloud.google.com/kubernetes-engine/` |
| **Red Hat OpenShift Container Platform** | `https://www.openshift.com/learn/topics/kubernetes/` |
| **Amazon Web Services — [[EKS]]** | `https://aws.amazon.com/es/eks/` |
| **Microsoft Azure — [[AKS]]** | `https://azure.microsoft.com/services/container-service/` |

Alternativamente, es posible instalar Kubernetes en **clústeres físicos (*bare metal*)** o en **máquinas virtuales propias** sobre plataformas como **OpenStack** o **VMware** (`p. 96`).

### 3. Kubernetes en AWS (`p. 97–98, 101`)

#### AWS Fargate (`p. 97`)
El material destaca que AWS anunció **[[AWS Fargate]]** (`https://aws.amazon.com/es/fargate/`) como opción para pagar por contenedores en lugar de gestionar y pagar por nodos subyacentes. El flujo mostrado consta de cinco etapas:
1. *Build a container image*
2. *Choose orchestrator*
3. *Define application*
4. *Launch containers*
5. *Run containers*

> [!note] Agregado por el agente
> La diapositiva 97 indica *"(no disponible)"* junto a AWS Fargate porque refleja la fecha en que se elaboró la presentación (circa 2018, coherente con las capturas de consola AWS de mayo de 2018). Actualmente AWS Fargate está disponible de forma general y se integra tanto con ECS como con [[EKS]].

#### Instalación autogestionada en instancias EC2 (`p. 98`)
También es posible instalar Kubernetes directamente sobre instancias de AWS utilizando:
- **Heptio**: `https://aws.amazon.com/es/quickstart/architecture/heptio-kubernetes/`
- **[[Kops]]**: `https://github.com/kubernetes/kops`

#### Ejemplo real en consola AWS EC2 (`p. 101`)
La captura de la consola AWS EC2 (región `eu-west-1`) muestra un *Classic Load Balancer* creado automáticamente por Kubernetes al exponer un servicio de tipo `LoadBalancer` (visto en la Parte 2, `p. 58`):
- Nombre / DNS: `a5ea04e2c633e11e896170afb7f57108-909932338.eu-west-1.elb.amazonaws.com`
- Estado: 3 de 3 instancias en servicio dentro de la VPC `vpc-0daa1a9311a64bb67`.
- Fecha de creación visible: `May 29, 2018`.

### 4. Google Kubernetes Engine (GKE) (`p. 102–108`)

**[[GKE]]** (*Google Kubernetes Engine*) es la solución gestionada de Kubernetes en Google Cloud Platform (GCP): se integra totalmente con GCP y se describe como ligera, ágil y capaz de operar desde cualquier equipo (`p. 103, 107`).

#### ¿Cómo funciona GKE? (`p. 104`)
GKE funciona mediante estructuras llamadas **Clusters** integradas con los servicios de GCP. Dentro de un *GKE Container Cluster*, el *Cluster Master* ejecuta los procesos de Kubernetes y planifica (*schedules*) los [[Pod|Pods]] sobre los nodos del clúster. En el espectro de gestión de GCP, GKE se sitúa en un punto intermedio entre el control total de infraestructura (**Compute Engine**) y el servicio totalmente gestionado sin gestión de clústeres (**App Engine**).

![[ed2-p104-arquitectura-gke.png]]
Arquitectura de [[GKE]] (*Cluster Master* planificando [[Pod|Pods]] en los nodos) y espectro de servicios de GCP según nivel de gestión (*App Engine* totalmente gestionado, *Kubernetes Engine* con gestión de clústeres y *Compute Engine* con mayor control).
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=104]] (diapositiva 104).

#### Ejemplo de servicio en GCP (`p. 102`)
La captura de consola de *Google Cloud Platform → Kubernetes Engine → Servicios* muestra el servicio `webgatos-service` en el clúster `curso-kubernetes` (namespace `default`), de tipo **Balanceador de carga**, con estado `Aceptar`, *Endpoint* `34.76.14.44:5000` y `1 / 1` grupo disponible.

#### Requisitos del laboratorio GKE (`p. 103, 105–108`)
- Una cuenta gratuita de Google Cloud Platform (GCP).
- La guía paso a paso de creación de clústeres de Kubernetes con GKE.

*(Las diapositivas 106–108 repiten el separador, la presentación y el cierre de laboratorio de GKE ya vistos en las diapositivas 103 y 105.)*

### 5. Azure Kubernetes Service (AKS) (`p. 109–111`)

**[[AKS]]** (*Azure Kubernetes Service*) es la solución gestionada de Kubernetes en Microsoft Azure, integrada completamente con la nube de Azure (`p. 110`).

#### Requisitos del laboratorio AKS (`p. 110–111`)
- Una cuenta gratuita de Azure.
- La guía paso a paso de creación de clústeres de Azure AKS.

> [!note] Agregado por el agente
> La diapositiva 110 contiene un error importante al reutilizar la plantilla de las secciones previas: menciona *"Nuestra Guia paso a paso de creación de Clusters de **AWS AKS**"*. AKS corresponde a **Microsoft Azure**, no a AWS (el servicio gestionado de AWS es **[[EKS]]**).

## Preguntas de repaso

> [!question]- ¿Qué opciones menciona el material para ejecutar Kubernetes en local y en qué se diferencian?
> [[Minikube]] (un único nodo virtualizado, ideal para aprender), `kube-spawn` (múltiples nodos locales) y Docker for Windows y Mac (integración directa con Docker Desktop) (`p. 89, 91`).

> [!question]- ¿Para qué sirven los cuatro comandos básicos de Minikube presentados en la diapositiva 92?
> `minikube ssh` abre una sesión SSH al nodo virtual, `minikube dashboard` lanza la interfaz web de administración, `minikube stop` detiene el clúster y `minikube delete` lo elimina por completo (`p. 92`).

> [!question]- ¿Qué servicios gestionados de Kubernetes en la nube presenta el curso y qué alternativas existen para AWS?
> Presenta **GKE** (Google Cloud), **OpenShift Container Platform** (Red Hat), **EKS** (AWS) y **AKS** (Azure). Además, en AWS menciona **Fargate** (pago por contenedores sin gestionar nodos) e instalación sobre instancias EC2 con **Heptio** o **kops** (`p. 95, 97–98`).

> [!question]- ¿Dónde se ubica GKE dentro del espectro de servicios de cómputo de Google Cloud Platform?
> En el nivel intermedio (*Cluster Management*): ofrece más control sobre los clústeres y contenedores que *App Engine* (*Fully-Managed*), pero delega más gestión operativa que *Compute Engine* (*More Control*) (`p. 104`).

> [!question]- ¿Qué relación existe entre un servicio de tipo `LoadBalancer` en Kubernetes y la consola de AWS o GCP?
> Al exponer un servicio como `LoadBalancer` en un clúster cloud, Kubernetes aprovisiona automáticamente un balanceador de carga nativo del proveedor (como un Classic Load Balancer ELB en AWS o un balanceador en GCP) con una dirección externa accesible desde Internet (`p. 58, 101–102`).
