# Introducción a Docker
- Docker es una plataforma de código abierto que permite a los desarrolladores empaquetar, enviar y ejecutar aplicaciones en contenedores. Las Images son plantillas de solo lectura con instrucciones para crear un contenedor. Los contenedores son entornos aislados y ligeros que contienen todo lo necesario para ejecutar una apliación (código, librerías, dependencias, etc.). 

## ¿Qué es una imagen de Docker?
- Una imagen de Docker es una plantilla de solo lectura que contiene todo lo necesario para ejecutar una aplicación, incluyendo el código, las librerías, las dependencias y el sistema operativo. Las imágenes se construyen a partir de un archivo llamado Dockerfile, que contiene instrucciones para crear la imagen.

## ¿Qué es un contenedor de Docker?
- Un contenedor de Docker es una instancia en ejecución de una imagen de Docker. Los contenedores son entornos aislados que contienen todo lo necesario para ejecutar una aplicación, incluyendo el código, las librerías y las dependencias. Los contenedores se pueden crear, iniciar, detener y eliminar de forma rápida y sencilla.

## Ventajas de Docker
- Portabilidad: Las imágenes de Docker son portables y se pueden ejecutar en cualquier entorno.
- Eficiencia: Los contenedores comparten el kernel del sistema operativo y solo incluyen las librerías y dependencias necesarias.
- Aislamiento: Los contenedores están aislados entre sí y del sistema operativo anfitrión.
- Escalabilidad: Los contenedores se pueden escalar horizontalmente para manejar cargas de trabajo variables.
- Seguridad: Los contenedores son seguros por defecto y se pueden ejecutar en entornos de producción.
- Entorno de desarrollo: Los contenedores proporcionan un entorno de desarrollo consistente y reproducible.

## Instalación de Docker y Docker Compose
- Docker se puede instalar en diferentes sistemas operativos como Windows, macOS y Linux. La instalación varía según el sistema operativo, pero generalmente implica descargar el instalador desde el sitio web oficial de Docker y seguir las instrucciones de instalación.
- Ubuntu : https://medium.com/alphaturing/installing-docker-and-docker-compose-on-your-linux-server-a4a60ed191ab
- Arch Linux : https://mpolinowski.github.io/docs/DevOps/Linux/2021-10-24--arch-linux-install-docker/2021-10-24/   - sudo pacman -S libxcrypt-compat

## Iniciar y detener el servicio de Docker
- sudo systemctl start docker : Iniciar el servicio de Docker
- sudo systemctl stop docker : Detener el servicio de Docker
- sudo systemctl restart docker : Reiniciar el servicio de Docker
- sudo systemctl enable docker : Habilitar el servicio de Docker para que se inicie automáticamente al arrancar el sistema
- sudo systemctl disable docker : Deshabilitar el servicio de Docker para que no se in  icie automáticamente al arrancar el sistema
- sudo systemctl status docker : Ver el estado del servicio de Docker

## Comandos: sesión
- docker login : Iniciar sesión en Docker Hub
- docker logout : Cerrar sesión en Docker Hub
- docker info : Información del sistema Docker
- docker info --format "{{.ServerVersion}}" : Información del sistema Docker con formato personalizado
- docker info | grep "Server Version" : Información del sistema Docker filtrada por versión del servidor

## Comandos: imágenes
- mvn clean install -DskipTests : empaquetar la aplicación en un archivo JAR
- docker build -t msvc-user:latest -f .\msvc-user\Dockerfile . : Construir una imagen , el . es para indicar la ruta actual
- docker images : Listar imágenes
- docker image ls : Listar imágenes
- docker rmi matichelo/msvc-user:1.0 : Eliminar una imagen
- docker rmi 13b0c3f8a1d : Eliminar una imagen por ID
- docker image prune : Eliminar imágenes no utilizadas
- docker image inspect msvc-user:1.0 : Inspeccionar una imagen
- docker build -t msvc-user --build-arg PORT=8005 -f .\msvc-user\Dockerfile .
- docker tag msvc-user:latest matichelo/msvc-user:1.0 : Crear una etiqueta para una imagen y subirla a Docker Hub
- docker push matichelo/msvc-user:1.0 : Subir una imagen a Docker Hub
- docker pull matichelo/msvc-user:latest : Descargar la última versión de una imagen de Docker Hub

## Comandos para contenedores
- docker ps : Listar contenedores en ejecución
- docker ps -q : Listar solo los IDs de los contenedores en ejecución
- docker ps -ls : Listar contenedores en ejecución con información adicional
- docker ps -a : Listar todos los contenedores, incluidos los detenidos
- docker ps -f "status=exited" : Listar solo los contenedores inactivos
- docker rm msvc-user : Eliminar un contenedor
- docker container prune : Eliminar contenedores no utilizados
- docker container inspect msvc-user : Inspeccionar un contenedor
- docker start msvc-user : Iniciar un contenedor detenido
- docker stop msvc-user : Detener un contenedor en ejecución
- docker restart msvc-user : Reiniciar un contenedor en ejecución
- docker run -d : Crear un contenedor en segundo plano -d (detach)
- docker attach msvc-user : Conectarse a un contenedor en ejecución

### Formas de Ejecutar un contenedor
- docker run --restart=always : Reiniciar un contenedor siempre que se detenga
- docker run -p 8001:8001 --rm -d  --name user msvc-user : creación de contenedor -d (detach) en segundo plano, --rm para eliminar el contenedor al detenerlo, -p para mapear el puerto  externo:interno, --name para darle un nombre al contenedor
- docker run -p 8001:8001 --rm -d --name msvc-user --network spring  msvc-user : Crear un contenedor en una red específica
- docker run -d -p 3307:3306 --name mysql8 --network spring -e MYSQL_ROOT_PASSWORD=matichelo17@ -e MYSQL_DATABASE=msvc_user -v data-mysql:/var/lib/mysql mysql:latest : -v esta conformado por data-mysql es el nombre del volumen, /var/lib/mysql es la ruta dentro del contenedor donde se almacenarán los datos de MySQL
- docker run -d -p 5434:5432 --name some-postgres --network spring -e POSTGRES_PASSWORD=Matichelo17 -e POSTGRES_DB=msvc_course -v data-postgres:/var/lib/postgresql/data postgres:13
- docker exec -it msvc-user /bin/sh : Ejecutar un comando en un contenedor en ejecución, exec es para ejecutar un comando en un contenedor en ejecución, -it es para interactuar con el contenedor, al diferencia de poner los dos es para ejecutar un comando en un contenedor en segundo plano
- docker run -it --name msvc-user msvc-user:latest /bin/sh : Crear y ejecutar un contenedor interactivo con un nombre específico y un shell de comandos
- docker run -it --name msvc-user msvc-user:latest /bin/bash : Crear y ejecutar un contenedor interactivo con un nombre específico y un shell de comandos bash
- sh/bash : diferencia entre sh y bash es que sh es un shell más básico y bash es un shell más avanzado con más características.
### imagenes ligeras
```
docker run -d \
  --name mysql8 \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=root \
  -p 3306:3306 \
  mysql:8.0
```
### Enviroment Variables
- docker run -p 80:80 -e PORT=80 --rm -d --name msvc-user msvc-user : Crear un contenedor con una variable de entorno
- docker run -p 8001:8005 --env PORT=8005 --rm -d --name msvc-user --network spring  msvc-user
- docker run -p 8001:8001 --env-file .\msvc-user\.env --rm -d --name msvc-user --network spring  msvc-user
    ### Arguments y Environment
    - Docker soporta dos tipos de variables que podemos configurar: ARG en tiempo de construcción de la imagen y ENV en tiempo de ejecución del contenedor.
    - ARG:  Se utiliza como variables solo dentro del Dockerfile pero no disponible en las instrucciones ENTRYPOINT O CMD,
tampoco en nuestro código o aplicación. Configurable dinámicamente en la construcción de la imagen con el comando --build-arg
    - ENV: Se utiliza dentro del Dockerfile y disponible también en nuestro código. Configurable dentro del Dockerfile con
la construcción ENV y via docker run con el comando -e o --env.
<!-- ### Container Healthcheck -->

### Network : Redes en Docker
- docker network ls : Listar redes
- docker network ls -q : Listar solo los IDs de las redes
- docker network create spring : Crear una red
- docker network connect spring msvc-user : Conectar un contenedor a una red
- docker network disconnect spring msvc-course : Desconectar un contenedor de una red
- docker network inspect spring : Inspeccionar una red
- docker network prune : Eliminar redes no utilizadas
- docker network rm spring : Eliminar una red
- docker network rm -f $(docker network ls -q) : Eliminar todas las redes

## Volumnes en Docker : Son almacenamientos persistentes para datos de contenedores.
- docker volume create data-mysql : Crear un volumen
- docker volume ls : Listar volúmenes
- docker volume rm data-mysql : Eliminar un volumen
- docker volume inspect data-mysql : Inspeccionar un volumen
- docker volume prune : Eliminar volúmenes no utilizados

## Contenedor Memory and CPU
- docker run -d --name msvc-user --memory 512m --cpus 1.0 msvc-user : Crear un contenedor con límite de memoria y CPU
- docker run -d --name msvc-user --memory 512m --cpus 1.0 --memory-swap 1g msvc-user : Crear un contenedor con límite de memoria y CPU y swap (swap es un espacio en disco utilizado como memoria virtual adicional 1g es el tamaño del swap que equivale a 1 GB, sirve para aumentar la memoria disponible del contenedor, pero puede afectar el rendimiento si se usa demasiado)

## Comandos para configurar, estadísticas, logs y monitoreo
- docker inspect msvc-user : Inspeccionar un contenedor ayuda ver toda la información del contenedor 
- docker inspect msvc-user --format "{{.State.Status}}" : Inspeccionar un contenedor y mostrar solo el estado
- docker inspect msvc-user --format "{{.State.Health.Status}}" : Inspeccionar un contenedor y mostrar solo el estado de salud
- docker stats msvc-user : Ver estadísticas en tiempo real de un contenedor
- docker stats : Ver estadísticas en tiempo real de todos los contenedores
- docker stats --no-stream : Ver estadísticas de un contenedor una sola vez
- docker stats --format "{{.Name}}: {{.CPUPerc}} ({{.MemUsage}})" : Ver estadísticas de un contenedor con formato personalizado
- docker logs msvc-user : Ver los registros de un contenedor
- docker logs -f msvc-user : Ver los registros de un contenedor y seguir los registros en tiempo real -f (follow)

## Comandos para Ejecuciones en terminal de contenedores
- docker cp msvc-user:/app/package.json . : Copiar archivos de un contenedor

# Interactuar con contenedores de base de datos
- docker run -it --rm --network spring mysql:latest /bin/bash : Crear un contenedor interactivo con un shell de comandos
- docker run -it --rm --network spring postgres:13 /bin/bash

```
$ mysql -h mysql8 -u root -p : -h es el host de la base de datos, -u es el usuario, -p es la contraseña
-> mysql> show databases;
-> mysql> use msvc_user;
-> mysql> show tables;
-> mysql> select * from user;

$ psql -h some-postgres -U postgres
-> postgres=# \l : Listar bases de datos
-> postgres=# \c msvc_course : Conectar a una base de datos
-> msvc_course=# \dt : Listar tablas
->postgres: \d+ course : Describir una tabla
-> msvc_course=# select * from course;
```

###  Versiones y significados

- latest : Etiqueta predeterminada que apunta a la versión más reciente. Es mutable: siempre apunta a la última versión subida, lo que puede causar inconsistencias si cambia, Ejemplo: docker pull nginx:latest.
- stable : Representa una versión probada y estable del software. Usada para entornos de producción, garantiza estabilidad pero no necesariamente incluye las últimas características, Ejemplo: docker pull mysql:stable.
- Número de versión : Indica una versión específica del software. Es inmutable: asegura que siempre se descargue la misma versión, ideal para reproducibilidad y control de versiones, Ejemplo: docker pull python:3.9.7.
- alpine : Versión ligera de la imagen basada en Alpine Linux, alpine Tamaño reducido, ideal para aplicaciones donde el rendimiento o almacenamiento son críticos, Ejemplo: docker pull node:alpine.
- slim : Variante optimizada y mínima de una imagen. Reduce el tamaño del contenedor al eliminar componentes no esenciales, sacrificando funcionalidad adicional, Ejemplo: docker pull python:3.9-slim.
- buster o bullseye : Versiones específicas de Debian usadas como base en imágenes oficiales. Indica la distribución de Linux subyacente, útil si se requiere compatibilidad con librerías específicas de esa versión, docker pull postgres:bullseye.
- nightly : Compilación nocturna, contiene los últimos cambios y características experimentales. Puede ser inestable, no se recomienda para entornos de producción, Ejemplo: docker pull redis:nightly.
rc (Release Candidate) : Versión candidata antes del lanzamiento oficial. Ideal para pruebas finales antes de adoptar la versión estable, Ejemplo: docker pull ubuntu:20.04-rc.




## Deploy in AWS EC2 Instance
- scp -> Secure Copy
- ssh -> Secure Shell
- -i -> Identity File
- yum -> Yellowdog Updater Modified
- apt -> Advanced Packaging Tool

## In terminal Instance Shh - Cloud
```
sudo yum update -y -> update all packages
sudo amazon-linux-extras install docker -> install docker of Amazon Linux
sudo service docker start -> start docker service
sudo systemctl start docker -> start docker service
(search Google) install docker-compose -> install docker-compose
sudo curl -SL https://github.com/docker/compose/releases/download/v2.32.2/docker-compose-linux-x86_64 -o /usr/local/bin/docker-compose -> download docker-compose
sudo chmod +x /usr/local/bin/docker-compose -> se le da permisos de ejecución +x es para dar permisos de ejecución
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose -> se crea un enlace simbólico es para que se pueda ejecutar el comando sin especificar la ruta completa
```	

## Términos comunes en Docker
- Imagen: Plantilla de solo lectura con instrucciones para crear un contenedor.
- Contenedor: Instancia en ejecución de una imagen.
- Dockerfile: Archivo de texto con instrucciones para construir una imagen.
- Docker Hub: Registro público de imágenes de Docker.
- Docker Compose: Herramienta para definir y ejecutar aplicaciones Docker de múltiples contenedores.
- Volumen: Almacenamiento persistente para datos de contenedores.
- Red: Mecanismo de comunicación entre contenedores.
- ARG: Variable en tiempo de construcción de la imagen.
- ENV: Variable en tiempo de ejecución del contenedor.
- Tag: Etiqueta que identifica una versión específica de una imagen.
- Build: Proceso de construcción de una imagen a partir de un Dockerfile.
- Pull: Descarga de una imagen desde un registro remoto.
- Push: Subida de una imagen a un registro remoto.
- Run: Creación y ejecución de un contenedor a partir de una imagen.
- Start: Inicio de un contenedor detenido.
- Stop: Detención de un contenedor en ejecución.
- Restart: Reinicio de un contenedor en ejecución.
- Attach: Conexión a un contenedor en ejecución.
- Exec: Ejecución de un comando en un contenedor en ejecución.
- Logs: Visualización de los registros de un contenedor.
- Stats: Estadísticas en tiempo real de un contenedor.
- Prune: Eliminación de contenedores, imágenes, volúmenes y redes no utilizados.
- Inspect: Análisis detallado de un contenedor, imagen, volumen o red.
- Network: Mecanismo de comunicación entre contenedores.
- Port: Puerto de red expuesto por un contenedor.
- Healthcheck: Comprobación de salud de un contenedor.
- Cap_add: Agregar capacidades al contenedor.
- Multi-stage: Construcción de imágenes en múltiples etapas.
- Dockerignore: Archivo para excluir archivos y directorios en la construcción de la imagen.
- Docker Swarm: Orquestador de contenedores integrado en Docker Engine.
- Kubernetes: Plataforma de orquestación de contenedores de código abierto.
- Helm: Gestor de paquetes para Kubernetes.
- Stage: Etapa en un Dockerfile que crea una capa en la imagen final.
- Compose: Herramienta para definir y ejecutar aplicaciones Docker de múltiples contenedores.
- Service: Definición de un contenedor en un archivo docker-compose.yml.
- Stack: Conjunto de servicios en un archivo docker-compose.yml.
- Orquestación: Coordinación de múltiples contenedores en un entorno distribuido.
- inconsistencias: Incompatibilidad entre versiones de software o dependencias.
- reproducibilidad: Capacidad de replicar un entorno de desarrollo o producción.
- críticos: Elementos esenciales o fundamentales para el funcionamiento de una aplicación.
- Swap: Espacio en disco utilizado como memoria virtual adicional.

## Cosas que faltan aprender
- Docker Swarm