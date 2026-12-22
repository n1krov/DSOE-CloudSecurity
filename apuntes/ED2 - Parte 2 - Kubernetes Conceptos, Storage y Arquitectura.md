---
tipo: apunte
materia: Kubernetes y Docker
fuente: "[[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf]]"
---
# ED2 - Parte 2 - Kubernetes: Conceptos, Storage y Arquitectura

*Cobertura: diapositivas 39–88 de [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf]].*

## Ideas principales

- [[Kubernetes]] es un orquestador *open source* creado por Google (evolución de Borg) que gestiona contenedores en clúster de forma **declarativa** y separa los nodos en *master nodes* (plano de control) y *worker nodes* (ejecución de cargas).
- El estado del clúster se almacena en [[etcd]] (clave-valor distribuido con consenso **RAFT**); el *API server* expone una interfaz REST consumida por [[kubectl]], los controladores y `kubelet`.
- El [[Pod]] es la unidad mínima desplegable (uno o más contenedores con IP y volúmenes compartidos) y es efímero; por ello se usan controladores ([[ReplicationController]], [[ReplicaSet]], [[Deployment]]) para garantizar réplicas, *self-healing*, *rolling updates* y *rollbacks*.
- Un [[Service (Kubernetes)|Service]] brinda una IP y nombre DNS estables para exponer y balancear carga entre pods dinámicos mediante [[Labels y Selectors|etiquetas]] (`ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName`).
- El almacenamiento persistente desacopla los datos del ciclo de vida del pod mediante [[Volumes (Kubernetes)|Volumes]], [[PersistentVolume|PV]], [[PersistentVolumeClaim|PVC]], [[StorageClass]] y el estándar [[Container Storage Interface (CSI)|CSI]]. Para cargas con estado se utiliza [[StatefulSet]].

## Desarrollo

### 1. Introducción declarativa y ecosistema (`p. 39–41, 46–47`)

[[Kubernetes]] es el estándar *de facto* para la orquestación de contenedores: es un proyecto *open source* originado en Google como evolución de *Borg* y permite gestionar contenedores sobre un clúster de forma **declarativa** (se describe el estado deseado en manifiestos YAML y el sistema trabaja para alcanzarlo y mantenerlo) (`p. 40`).

Su ecosistema es *multi-cloud* e híbrido (AWS, Azure, Google Cloud y *on-premise*), relevante para evitar ataduras en software empresarial (`p. 41`). Entre las distribuciones mencionadas (`p. 46`):
- **Local**: [[Minikube]] y MicroK8s.
- **Cloud *open source***: [[Kops]].
- **Cloud nativas gestionadas**: [[AKS]] (Azure), [[EKS]] (AWS) y [[GKE]] (Google Cloud; en la diapositiva figura como *"KUBERNETES"*).

También puede desplegarse sobre **bare metal / on-premise** integrando almacenamiento distribuido como GlusterFS (`p. 47`).

![[ed2-p047-kubernetes-on-premise.png]]
Esquema de [[Kubernetes]] sobre servidores físicos (*bare metal*) con un clúster de 3 nodos y almacenamiento distribuido con GlusterFS.
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=47]] (diapositiva 47).

### 2. Arquitectura del clúster: Master y Worker Nodes (`p. 42–45, 48–49, 84–88`)

Un clúster de Kubernetes se divide en **master nodes** (capa de control; en principio no ejecutan contenedores de usuario) y **worker nodes** (ejecutan los contenedores de usuario). En entornos locales se suele usar un solo nodo que cumple ambos roles (`p. 42`).

![[ed2-p042-arquitectura-master-worker.png]]
[[Arquitectura de Kubernetes]] mostrando los componentes del *master* (`authorization`, API `REST`, `Scheduler` / `scheduling actuator`, `Controller Manager`), el almacén distribuido [[etcd]] y los *worker nodes* con `kubelet`, Docker y [[Pod|Pods]].
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=42]] (diapositiva 42).

#### Componentes del Master Node (`p. 43, 48–49`)
- **API Server**: *frontend* del plano de control que valida y configura objetos (pods, servicios, replication controllers) y expone operaciones REST con autenticación/autorización para [[kubectl]] y los demás componentes (`p. 43, 48`).
- **Scheduler**: decide en qué *worker node* se programará cada pod (`p. 42`).
- **Controller Manager**: ejecuta bucles de control continuos que comparan el estado actual del clúster con el estado deseado y actúan para corregir diferencias (`p. 42–43`).
- **[[etcd]]**: almacén clave-valor distribuido (desarrollado inicialmente por CoreOS) que guarda la configuración y el estado del clúster. Sus instancias forman una red que elige líder y seguidores y acuerdan los valores antes de persistirlos en disco usando el protocolo de consenso **RAFT**. En producción se despliegan en número **impar** (habitualmente 3, o 5 en clústeres muy grandes) (`p. 43, 48–49`).

![[ed2-p049-etcd-raft.png]]
Consenso **RAFT** entre tres nodos de [[etcd]] para mantener un estado distribuido consistente en el plano de control.
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=49]] (diapositiva 49).

#### Componentes de los Worker Nodes (`p. 44`)
- **`kubelet`**: consulta el estado de [[etcd]] a través de la API REST para verificar qué contenedores tiene asignados y crea o elimina contenedores en el nodo que gestiona.
- **`kube-proxy`**: gestiona la red y el *service discovery* entre contenedores creando reglas de `iptables`.
- **Runtime de contenedores**: Docker (aunque el material también menciona `rkt` en `p. 86` al señalar la relación entre Docker y Kubernetes).

![[ed2-p044-worker-node-kube-proxy.png]]
Flujo de tráfico en los *worker nodes* desde Internet y un `Service: Load Balancer` hacia las reglas de `iptables` gestionadas por `kube-proxy` hasta los [[Pod|Pods]] en Docker, junto con `kubelet` en cada nodo.
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=44]] (diapositiva 44).

![[ed2-p045-minikube-vs-cluster.png]]
Comparación entre [[Minikube]] (todo en un único nodo) frente a un clúster multi-nodo (1 *master* + 3 *workers*), y flujo de la pila `DEVOPS` → `kubectl` → `MASTER` → `NODE` → `POD` → `DOCKER`.
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=45]] (diapositiva 45).

![[ed2-p087-arquitectura-kubernetes-completa.png]]
Diagrama resumen de [[Arquitectura de Kubernetes]]: el usuario interactúa mediante [[kubectl]] contra el *Kubernetes Master* (`Replication Controllers`), que coordina los nodos (`Services`, `Pods` y contenedores internos).
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=87]] (diapositiva 87).

### 3. Conceptos núcleo: Pod, ReplicationController, ReplicaSet y Deployment

#### Pod (`p. 50–51`)
El [[Pod]] es la **unidad mínima lógica desplegable** en Kubernetes:
- Contiene un grupo de contenedores co-localizados (usualmente uno, o varios como un contenedor principal más un *sidecar container*) y volúmenes.
- Los contenedores dentro de un mismo Pod comparten *namespace* de red, dirección IP, `localhost` y volúmenes.
- Es un recurso **efímero / no durable**: puede fallar o eliminarse y no se recrea por sí mismo.

![[ed2-p050-estructura-pod.png]]
Estructura interna de un [[Pod]]: una única IP compartida (`10.1.0.1`), contenedor principal, *sidecar container* y volúmenes montables (GCE, NFS, AWS).
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=50]] (diapositiva 50).

#### ReplicationController (`p. 52`)
El [[ReplicationController]] asegura que un número especificado de réplicas de un pod esté ejecutándose en todo momento: aporta **self-healing** (si un pod cae, crea otro a partir de la plantilla) y permite escalar horizontalmente modificando el número de copias (`p. 52`).

![[ed2-p052-replication-controller.png]]
Funcionamiento de un [[ReplicationController]] manteniendo el número deseado de réplicas de [[Pod|Pods]] y aplicando *self-healing* cuando una instancia falla.
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=52]] (diapositiva 52).

> [!note] Agregado por el agente
> La diapositiva 52 contiene errores tipográficos (*"Controllerse"*, *"ReplicationControllerse"*). En Kubernetes moderno, `Deployment` + [[ReplicaSet]] reemplazaron al uso directo de `ReplicationController` para la mayoría de las cargas sin estado.

#### Deployment y ReplicaSet (`p. 51, 61–62, 69–71, 74–75`)
Un [[Deployment]] es una abstracción de alto nivel que gestiona la ejecución de una o varias réplicas de un mismo pod (creando y administrando objetos [[ReplicaSet]] subyacentes para cada versión):
- Mantiene vivos los pods deseados y los reinicia ante fallos (*self-healing*).
- Permite **rolling updates** (reemplazar pods antiguos por nuevos de uno en uno sin *downtime*).
- Mantiene un historial de revisiones que permite realizar **rollbacks** a versiones anteriores (`p. 62`).
- El escalado horizontal se realiza ajustando el número de réplicas (`p. 70, 74`).

![[ed2-p062-deployment-replicasets.png]]
Relación entre un [[Deployment]] y múltiples [[ReplicaSet|ReplicaSets]] (`V1`, `V2`, `V3`) que despliegan pods repartidos entre los nodos del clúster, habilitando actualizaciones progresivas y *rollbacks*.
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=62]] (diapositiva 62).

> [!note] Agregado por el agente
> En el texto de la diapositiva 62 se escribe *"sobre el concepto de Replica Controllers"*, aunque el propio diagrama de la diapositiva muestra correctamente objetos `REPLICA SET`.

Comandos básicos de Deployment (`p. 71, 74–75`):

```bash
# Crear un deployment con imagen kubernetes-bootcamp:v1
kubectl create deployment kubernetes-bootcamp \
  --image=jocatalin/kubernetes-bootcamp:v1

# Consultar deployments y pods
kubectl get deployments
kubectl get pods

# Escalar horizontalmente a 2 réplicas
kubectl scale deployment/kubernetes-bootcamp --replicas=2

# Eliminar un deployment
kubectl delete deployment kubernetes-bootcamp

# Obtener la IP de un pod específico (p. 75)
kubectl describe pod webgatos2-574465c7db-wjzf9 \
  | grep IP | sed -E 's/IP:[[:space:]]+//'
```

> [!note] Agregado por el agente
> En la diapositiva 75, el comando aparece con un error de sintaxis regex: `sed -E 's/IP:[:space:]+//'`. En expresiones regulares POSIX extendidas se requieren corchetes dobles (`[[:space:]]+`) para coincidir con espacios en blanco. Además, la diapositiva 75 aclara que al acceder a un servicio asociado a varias réplicas, el balanceo por defecto es *RoundRobin*.

#### Manifiestos YAML de ejemplo (`p. 66, 69, 73`)

En `p. 66` se muestra el inicio del archivo `simple-web.yml` (solo las líneas 1–16 de 40 son visibles en la captura):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-svc
  labels:
    app: hello-world
spec:
  type: NodePort
  ports:
  - port: 8080
    nodePort: 30001
    protocol: TCP
  selector:
    app: hello-world
---
apiVersion: apps/v1
```

*Nota: las líneas 17–40 de `simple-web.yml` y la parte inferior de `ping-deploy.yml` (`p. 69`, Deployment con `replicas: 3`, `matchLabels` y contenedor `busybox`) aparecen recortadas dentro de las capturas originales del PDF.*

### 4. Servicios y Service Discovery (`p. 53–60, 63–65, 72–73`)

Como los [[Pod|Pods]] son no permanentes y cada uno recibe una IP propia que cambia al recrearse, los *frontends* no pueden depender de direcciones IP fijas para hablar con los *backends* (`p. 54, 64`). Un [[Service (Kubernetes)|Service]] resuelve este problema ofreciendo:
- Una dirección IP virtual estable y un **nombre DNS interno** para un conjunto de pods identificados mediante [[Labels y Selectors|etiquetas]] (`selector`).
- Balanceo de carga entre los pods que coinciden con la etiqueta (por defecto *RoundRobin*, `p. 75`).
- Posibilidad de publicar la aplicación hacia el exterior del clúster (`p. 51, 57, 63`).

![[ed2-p053-service-discovery-pods.png]]
Un [[Service (Kubernetes)|Service]] con IP virtual (`10.8.244.60`) enruta tráfico hacia dos [[Pod|Pods]] efímeros con sus propias IPs (`10.1.0.1` y `10.1.0.2`).
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=53]] (diapositiva 53).

#### Definición YAML de un Service (`p. 65`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376
```

Este objeto REST (cuyo nombre debe ser una etiqueta RFC 1035 válida) crea `my-service` y dirige el tráfico TCP del puerto `80` al puerto `9376` de cualquier pod con la etiqueta `app=MyApp` (`p. 65`). Repositorio de ejemplo citado en el material: `https://github.com/GinoLucianoRojo1993/Course_Kubernetes_Deep_Dive_NP/tree/master/lesson-networking` (`p. 66`).

#### Tipos de servicios (`p. 57–59, 72`)

| Tipo | Alcance y comportamiento |
| --- | --- |
| **`ClusterIP`** (por defecto) | Asigna una IP interna propia; accesible solo desde dentro del clúster. |
| **`NodePort`** | Expone un puerto en todos los nodos del clúster; accesible también desde fuera (`<IP-Nodo>:<NodePort>`). |
| **`LoadBalancer`** | Se integra con el balanceador de carga de la plataforma cloud pública (ej. ELB en AWS). |
| **`ExternalName`** | Mapea el servicio a un nombre DNS externo (`p. 59`). |

![[ed2-p072-clusterip-nodeport-loadbalancer.png]]
Comparativa entre `ClusterIP`, `NodePort` y `LoadBalancer` (izquierda) y enrutamiento de un servicio `NodePort` (`my-svc`, puerto `3126`) accesible a través de la IP de cualquiera de los nodos del clúster (derecha).
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=72]] (diapositiva 72).

Referencias citadas en `p. 59`:
- `https://kubernetes.io/docs/concepts/services-networking/service/`
- `https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0`

#### Comandos de Services y ejemplo en AWS (`p. 55–58`)

```bash
# Exponer un deployment como NodePort o LoadBalancer
kubectl expose deployment kubernetes-bootcamp --type=NodePort --port=8080
kubectl expose deployment kubernetes-bootcamp --type=LoadBalancer --port=8080

# Inspeccionar y borrar servicios
kubectl get services
kubectl describe services/kubernetes-bootcamp
kubectl delete service kubernetes-bootcamp
```

En `p. 56` se muestra el acceso en local (`http://192.168.99.101:30538`) al pod `kubernetes-bootcamp-6b476748f8-9hmpw`. En `p. 58`, la salida de `kubectl describe` con `LoadBalancer` en AWS muestra un *LoadBalancer Ingress* (`a5ea04e2c633e11e896170afb7f57108-909932338.eu-west-1.elb.amazonaws.com`), `Port: 8080/TCP`, `TargetPort: 8080/TCP`, `NodePort: 32529/TCP` y `Endpoints: 100.98.88.132:8080`.

#### Ejemplo de arquitectura multicapa (`p. 60`)

![[ed2-p060-app-frontend-backend-pvc.png]]
Arquitectura de aplicación web completa en [[Kubernetes]]: un `Load Balancer` expone el [[Deployment]] `Web front-end` (con su [[PersistentVolumeClaim|PVC]]), que accede mediante un [[Secret (Kubernetes)|Secret]] y un [[Service (Kubernetes)|Service]] interno en el puerto `:3306` al [[Deployment]] `DB back-end` (también respaldado por un PVC).
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=60]] (diapositiva 60).

### 5. Storage en Kubernetes (`p. 76–82`)

El almacenamiento persistente busca **desacoplar los datos del ciclo de vida del [[Pod]]** para que no se pierdan si el pod se reinicia o se mueve de nodo (`p. 80–81`).

![[ed2-p080-storage-desacoplamiento-pod.png]]
Principio fundamental de [[Volumes (Kubernetes)|Kubernetes Volumes]]: desacoplar el almacenamiento persistente de la vida efímera del [[Pod]].
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=80]] (diapositiva 80).

#### Container Storage Interface (CSI) (`p. 77`)
[[Container Storage Interface (CSI)|CSI]] es la interfaz estándar tipo *plugin* que permite conectar proveedores externos de almacenamiento con el subsistema de volúmenes persistentes (*PV Subsystem*) de Kubernetes (`pv`, `pvc`, `sc`). Repositorio citado: `https://github.com/GinoLucianoRojo1993/Course_Kubernetes_Deep_Dive_NP/tree/master/lesson-storage`.

![[ed2-p077-csi-interfaz-storage.png]]
Arquitectura de [[Container Storage Interface (CSI)]]: conecta almacenamiento externo con el subsistema de volúmenes persistentes de Kubernetes ([[PersistentVolume|PV]], [[PersistentVolumeClaim|PVC]] y [[StorageClass|SC]]).
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=77]] (diapositiva 77).

#### PV, PVC y StorageClass (`p. 79, 82`)
- **[[PersistentVolume]] (`pv`)**: recurso de almacenamiento concreto en el clúster (por ejemplo, un disco persistente de nube `GCEPersistentDisk` con `Size: 30GB` e `IOPS: 60`).
- **[[PersistentVolumeClaim]] (`pvc`)**: solicitud de almacenamiento que hace un usuario o pod (indicando tamaño, modo de acceso y, opcionalmente, una clase).
- **[[StorageClass]] (`sc`)**: permite el **aprovisionamiento dinámico** de PVs (*"Making things dynamic!"*) integrándose con *plugins* de proveedores como Portworx o StorageOS.

![[ed2-p079-storage-pv-pvc-sc.png]]
Flujos de almacenamiento en Kubernetes: dinámico (`pod -> pvc -> sc`), proveedores externos mediante plugins (`Portworx`, `StorageOS`), estático (`pod -> pvc -> pv`) y ejemplo concreto con `GCEPersistentDisk` (`Standard`/`SSD`) mapeado a un [[PersistentVolume|PV]].
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=79]] (diapositiva 79).

#### Aprovisionamiento dinámico y `aws-pvc.yml` (`p. 82`)

![[ed2-p082-pvc-control-loop.png]]
Bucle de control del subsistema PV (`PV Subsystem Control Loop`): detecta un nuevo [[PersistentVolumeClaim|PVC]] en el *K8s API Server* y crea dinámicamente un nuevo [[PersistentVolume|PV]].
Fuente: [[ED2-Hackademy Kubernetes y Docker Fundamentals.pptx-1.pdf#page=82]] (diapositiva 82).

Manifiesto `aws-pvc.yml` y verificación (`p. 82`):

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: aws-fast
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast
  resources:
    requests:
      storage: 10Gi
```

```bash
kubectl apply -f aws-pvc.yml
# persistentvolumeclaim/aws-fast created

kubectl get pvc
# NAME       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
# aws-fast   Bound    pvc-3ec88edf-8ab6-11e8-8a01-060a650e58be   10Gi       RWO            fast           26s
```

> [!note] Agregado por el agente
> El título de la diapositiva 82 contiene el error tipográfico *"Como se prodece desde un POD hacia un PVC?"* (por *"procede"*). La salida de `kubectl get pv` al pie de la captura aparece recortada (solo se alcanza a leer la fila de encabezados).

#### StatefulSet (`p. 80`)
Para bases de datos replicadas y tolerantes a fallos, el material introduce **[[StatefulSet]]** (`https://kubernetes.io/docs/concepts/workloads`), que garantiza:
- Identificadores de red estables y únicos por pod.
- Almacenamiento persistente estable asociado a cada pod.
- Despliegue y escalado ordenado.
- Terminado y borrado ordenado.

### 6. Cliente `kubectl` y comandos útiles (`p. 83–84, 88`)

**[[kubectl]]** es una herramienta CLI escrita en Go (no requiere *runtime* ni VM adicional) que actúa como cliente de la **API REST HTTP** de Kubernetes (`p. 84, 88`). Conceptualmente cumple un rol similar a la CLI de Docker, aunque sus comandos y opciones son distintos. Documentación de instalación citada: `https://kubernetes.io/docs/user-guide/prereqs/`.

Tabla de comandos útiles (`p. 83`):

| Acción | Comando |
| --- | --- |
| Aplicar configuración YAML | `kubectl apply -f <archivo.yml>` |
| Inspeccionar rollout en curso | `kubectl rollout status deployment/<nombre>` |
| Ver historial de rollouts | `kubectl rollout history deployment/<nombre>` |
| Rollback a la versión anterior | `kubectl rollout undo deployment/<nombre>` |
| Rollback a una revisión específica | `kubectl rollout undo deployment/<nombre> --to-revision=<n>` |

> [!note] Agregado por el agente
> La tabla original de la diapositiva 83 lista `kubectl rollout status` dos veces y contiene el typo *"Rollback to any version version"*.

## Preguntas de repaso

> [!question]- ¿Por qué los nodos master con `etcd` deben desplegarse en número impar en producción?
> Porque `etcd` utiliza el protocolo de consenso **RAFT**, en el que los nodos eligen un líder y acuerdan los cambios por mayoría antes de persistirlos en disco. Un número impar (habitualmente 3 o 5) evita empates y maximiza la tolerancia a fallos (`p. 43, 49`).

> [!question]- ¿Qué función cumple cada uno de los dos componentes principales de un *worker node*?
> `kubelet` consulta el estado deseado en `etcd` vía la API REST y crea o elimina los contenedores asignados al nodo; `kube-proxy` gestiona la red y el *service discovery* creando reglas de `iptables` (`p. 44`).

> [!question]- ¿Qué problema resuelve un `Service` frente a la naturaleza efímera de los `Pods`?
> Los Pods cambian de dirección IP cada vez que se destruyen y recrean; el Service agrupa los pods mediante etiquetas (`selector`) y les provee una IP virtual y un nombre DNS estables, balanceando la carga entre ellos (por defecto *RoundRobin*) (`p. 53–54, 64, 75`).

> [!question]- ¿En qué se diferencian `ClusterIP`, `NodePort`, `LoadBalancer` y `ExternalName`?
> `ClusterIP` solo es accesible dentro del clúster; `NodePort` abre un puerto en todos los nodos permitiendo acceso externo; `LoadBalancer` integra un balanceador gestionado de la nube pública; `ExternalName` enlaza con un nombre DNS externo (`p. 59, 72`).

> [!question]- ¿Qué diferencia hay entre un `PersistentVolume` (PV), un `PersistentVolumeClaim` (PVC) y una `StorageClass` (SC)?
> El PV representa el recurso de almacenamiento real; el PVC es la solicitud de almacenamiento que declara el usuario/pod; la `StorageClass` habilita el aprovisionamiento dinámico de nuevos PVs cuando aparece un PVC que la referencia (`p. 79, 82`).
