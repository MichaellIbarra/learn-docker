# Introducción a Kubernetes
- Kubernetes es una plataforma de código abierto para la automatización de la implementación, escalado y operación de aplicaciones en contenedores. Permite gestionar aplicaciones en contenedores de forma eficiente y escalable, facilitando la orquestación de contenedores en un clúster. 

## Ventajas de Kubernetes
- Escalabilidad: Permite escalar aplicaciones de forma horizontal y vertical.
- Alta disponibilidad: Garantiza que las aplicaciones estén siempre disponibles y en funcionamiento.
- Gestión de contenedores: Facilita la gestión y orquestación de contenedores
- Despliegue continuo: Permite realizar despliegues de aplicaciones de forma continua y sin interrupciones.

## Instalación de Kubernetes
https://phoenixnap.com/kb/install-minikube-on-ubuntu

## Comandos básicos de Kubernetes
- minikube start --driver=hyperv  -> para iniciar minikube con el driver de hyperv
- minikube status -> para ver el estado de minikube
- minikube dashboard
- kubectl create deployment mysql8 --image=mysql:8 --port=3306 -> para crear un deployment de mysql8
- deployment-user.yaml
- kubectl get deployments -> para ver los deployments
- kubectl get services -> para ver los servicios
- kubectl get pods -> para ver los pods
- kubectl describe pod mysql8-7b4d7c6d8b-7z5zv -> para ver la descripción de un pod
- kubectl logs mysql8-78cbd8798-tx7hl -> para ver los logs de un pod
- kubectl delete deployment mysql8 -> para eliminar un deployment
- kubectl create deployment mysql8 --image=mysql:8 --port=3306 --dry-run=client -o yaml > deployment-mysql.yaml -> para crear un deployment y guardarlo en un archivo yaml
- kubectl create deployment msvc-user --image=michaellibarra/msvc-user:latest --port=8001 --dry-run=client  -o yaml > deployment-user.yaml -> para crear un deployment y guardarlo en un archivo yaml
- kubectl get service msvc-user -o yaml > svc-user.yaml -> para guardar un servicio en un archivo yaml
- kubectl apply -f deployment-mysql.yaml -> para aplicar un archivo yaml
- kubectl delete -f .\deployment-mysql.user -> para eliminar un archivo yaml
- kubectl apply -f .\deployment-user.yaml -> para aplicar un archivo yaml
kubectl expose deployment mysql8 --port=3306 --type=  -> para exponer un deployment como un servicio, type existe ClusterIP, NodePort, LoadBalancer y ExternalName, ClusterIP es el valor por defecto y es el que se usa para comunicar los pods entre sí, NodePort expone el servicio en un puerto fijo en cada nodo, LoadBalancer expone el servicio a través de un balanceador de carga y ExternalName expone el servicio como un nombre DNS.
kubectl create deployment msvc-user --image=michaellibarra/msvc-user --port=8001 -> para crear un deployment de msvc-user
kubectl expose deployment msvc-user --port=8001 --type=LoadBalancer -> para exponer un deployment como un servicio de tipo LoadBalancer
kubectl expose deployment msvc-user --port=8001 --target-port=8001 --name=msvc-user --type=ClusterIP -> para exponer un deployment como un servicio de tipo ClusterIP
minikube service msvc-user --url -> para obtener la url del servicio msvc-user
 kubectl set image deployment msvc-user msvc-user=michaellibarra/msvc-user:latest -> para actualizar la imagen de un deployment
 kubectl scale deployment msvc-user --replicas=1 -> para escalar un deployment
 # Elimina el pod con el estado ImagePullBackOff
 kubectl delete pod msvc-user-6bf6fd974c-jmzqb
kubectl get service mysql8 -o yaml > svc-mysql.yaml -> para guardar un servicio en un archivo yaml
kubectl apply -f .\deployment-postgres.yaml -f .\svc-postgres.yaml
kubectl get sc -> para ver los storage class disponibles en el clúster que nos sirve para definir el tipo de almacenamiento que se va a utilizar
kubectl apply -f .\mysql-pv.yaml -f .\mysql-pvc.yaml -> para aplicar un archivo yaml de volumen persistente y de volumen persistente claim
- kubectl get pv -> para ver los volúmenes persistentes
- kubectl get pvc -> para ver los volúmenes persistentes claim
- kubectl get pods -o wide -> para ver los pods con más información
- kubectl apply -f .\configmap.yaml -> para aplicar un archivo yaml de configmap
kubectl get configmap -> para ver los configmaps
- kubectl apply -f .\secret.yaml -> para aplicar un archivo yaml de secret
kubectl get secret -> para ver los secrets
- kubectl create clusterrolebinding admin --clusterrole=cluster-admin --serviceaccount=default:default -> para crear un clusterrolebinding con el rol cluster-admin y el serviceaccount default:default que es el que se utiliza por defecto en el clúster que utiliza para dar permisos de administrador en el clúster  a un service account en un namespace

# Términos comunes en Kubernetes
- Spring cloud kubernetes: Herramienta que permite integrar aplicaciones Spring Boot con Kubernetes.
- DiscoveryClient: Resuelve nombres de servicios en un entorno de microservicios.
- Spring Cloud Config: Herramienta para centralizar la configuración de aplicaciones.
- Spring Cloud LoadBalancer: Herramienta para balancear la carga de peticiones entre instancias de un servicio, tipo de balanceo RoundRobin es el valor por defecto lo que significa que se distribuyen las peticiones de manera equitativa entre las instancias, decir que distribuye de forma que cada instancia reciba la misma cantidad de peticiones.
- Kubectl: Herramienta de línea de comandos para interactuar con clústeres de Kubernetes.
- Minikube: Herramienta que permite ejecutar un clúster de Kubernetes local en una máquina virtual.
- Pod: Unidad básica de ejecución en Kubernetes, formado por uno o más contenedores.
- Deployment: Controlador que define cómo se crean y actualizan los pods.
- Service: Abstracción que define un conjunto de pods y una política de acceso a ellos.
- Namespace: Espacio lógico que permite dividir un clúster en múltiples entornos aislados.
- Node: Máquina física o virtual que forma parte de un clúster de Kubernetes.
- Cluster: Conjunto de nodos que ejecutan aplicaciones en contenedores gestionados por Kubernetes.
- Container: Instancia en ejecución de una imagen de contenedor.
- Image: Plantilla de solo lectura con instrucciones para crear un contenedor.
- Volume: Almacenamiento persistente para datos de contenedores.
- Network: Mecanismo de comunicación entre contenedores y nodos.
- Ingress: Controlador que gestiona el tráfico de red hacia los servicios de un clúster.
- ConfigMap: Objeto que almacena configuraciones de aplicaciones en formato clave-valor.
- Secret: Objeto que almacena información sensible en formato clave-valor.
- PersistentVolume: Almacenamiento persistente que puede ser reclamado por un pod.
- PersistentVolumeClaim: Solicitud de almacenamiento persistente por parte de un pod.
- StatefulSet: Controlador que garantiza la identidad y el orden de los pods.
- DaemonSet: Controlador que garantiza que un pod se ejecute en cada nodo del clúster.
- Job: Controlador que ejecuta tareas completas o en lotes.
- CronJob: Controlador que ejecuta tareas en función de un horario programado.
- Helm: Gestor de paquetes para Kubernetes.
- Imperative: Modelo de gestión de recursos en Kubernetes basados en comandos.
- Declarative: Modelo de gestión de recursos en Kubernetes basados en archivos YAML.
- Replica Sets: Controlador que garantiza un número específico de réplicas de un pod.
- Jobs: Controlador que ejecuta tareas completas o en lotes.
- ClusterIP: Tipo de servicio que expone un servicio solo dentro del clúster.
- NodePort: Tipo de servicio que expone un servicio en un puerto fijo en cada nodo.
- LoadBalancer: Tipo de servicio que expone un servicio a través de un balanceador de carga.
- ExternalName: Tipo de servicio que expone un servicio como un nombre DNS.
- Ingress Controller: Controlador que gestiona el tráfico de red hacia los servicios de un clúster.
- Kind: Tipo de recurso en Kubernetes, como Pod, Deployment, Service, etc.
- API Server: Componente de Kubernetes que expone la API REST del clúster.
- Controller Manager: Componente de Kubernetes que gestiona los controladores de nivel superior.
- Scheduler: Componente de Kubernetes que asigna pods a nodos en función de recursos y restricciones.
- Kubelet: Agente que ejecuta en cada nodo y se encarga de la gestión de contenedores.
- Kube Proxy: Componente de Kubernetes que gestiona el tráfico de red en un clúster.
- Kube DNS: Servicio de resolución de nombres de dominio en un clúster de Kubernetes.
- HostPath: Tipo de volumen que monta un directorio del nodo en un pod.
- EmptyDir: Tipo de volumen que se crea y se destruye junto con un pod.
- Secret: Objeto que almacena información sensible en formato clave-valor.
- Volumes: Almacenamiento persistente para datos de contenedores.
- NodePort: Tipo de servicio que expone un servicio en un puerto fijo en cada nodo, a lo que se puede acceder desde fuera del clúster, pero no es recomendable para producción ya que no es seguro porqué expone el puerto de cada nodo.
- MiniKube: Herramienta que permite ejecutar un clúster de Kubernetes local en una máquina virtual.
- Nodo: Máquina física o virtual que forma parte de un clúster de Kubernetes.
- persistentVolumeClaim: Solicitud de almacenamiento persistente por parte de un pod.
- Client Discovery: Resuelve nombres de servicios en un entorno de microservicios.
- Escalar Horizontal y Vertical: Escalar aplicaciones de forma horizontal (añadiendo más instancias) y vertical (aumentando los recursos de una instancia), ejemplo horizontal es todo lo que se hace con kubectl scale deployment msvc-user --replicas=1, y vertical es lo que se hace con kubectl set resources deployment msvc-user --limits=cpu=500m,memory=512Mi --requests=cpu=250m,memory=256Mi.

- Pod: Unidad básica de ejecución en Kubernetes, que puede contener uno o más contenedores y comparte el mismo espacio de red y almacenamiento.
- Worker Node: Nodo que ejecuta aplicaciones en contenedores y es gestionado por el master node, es como ua maquina virtual que ejecuta los pods y servicios.
- kubelet: Agente que se ejecuta en cada nodo y se encarga de la gestión de contenedores, asegurando que los pods estén en el estado deseado.
- kube-proxy: Componente que gestiona el tráfico de red en un clúster de Kubernetes, asegurando que las solicitudes se dirijan a los pods correctos.
- Master Node: Controla el clúster de Kubernetes y gestiona los nodos worker, es el que se encarga de la orquestación de los pods y servicios.
- Control Plane: Conjunto de componentes que gestionan el estado del clúster, incluyendo
- API Server, Controller Manager, Scheduler y etcd : El API Server expone la API REST del clúster, el Controller Manager gestiona los controladores de nivel superior, el Scheduler asigna pods a nodos en función de recursos y restricciones, y etcd es una base de datos distribuida que almacena la configuración del clúster.

## Objetos de Kubernetes
- Pod: Unidad básica de ejecución en Kubernetes, que puede contener uno o más contenedores y comparte el mismo espacio de red y almacenamiento.
- Deployment: Controlador que define cómo se crean y actualizan los pods, permitiendo gestionar el ciclo de vida de las aplicaciones.
- Service: Abstracción que define un conjunto de pods y una política de acceso a ellos, permitiendo exponer aplicaciones a través de una dirección IP estable.
- Namespace: Organizar por grupo de trabajo los recursos de un clúster, permitiendo dividir un clúster en múltiples entornos aislados.
- Node: Máquina física o virtual que forma parte de un clúster de Kubernetes, donde se ejecutan los pods y servicios.
- ConfigMap: Objeto que almacena configuraciones de aplicaciones en formato clave-valor,
- Secret: Objeto que almacena información sensible en formato clave-valor, como contraseñas o claves API.
- PersistentVolume: Almacenamiento persistente que puede ser reclamado por un pod, permitiendo almacenar datos de forma duradera.