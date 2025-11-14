# Qués es Docker Compose
- El uso de Docker Compose su alcance es para definir y ejecutar aplicaciones Docker de múltiples contenedores pero no
para diferentes máquinas. Docker Compose se encarga de crear y gestionar la red y los volúmenes necesarios, además de los contenedores.

- docker-compose up -d : Crear y ejecutar contenedores en segundo plano
- docker-compose down -v : Detener y eliminar contenedores, redes y volúmenes
- docker-compose ps : Listar contenedores
- docker-compose logs : Ver los registros de los contenedores
- docker-compose exec msvc-user bash : Ejecutar un shell de comandos en un contenedor
- docker-compose build : Construir imágenes de contenedores
- docker-compose up -d --build : Crear y ejecutar contenedores con la construcción de imágenes

### Qué es un Dockerfile
- Un Dockerfile es un archivo de texto que contiene una serie de instrucciones que Docker utilizará para construir una
imagen de contenedor. Cada instrucción en un Dockerfile crea una capa en la imagen final.


### Deploy in AWS EC2 Instance
- scp -> Secure Copy
- ssh -> Secure Shell
- -i -> Identity File
- yum -> Yellowdog Updater Modified
- apt -> Advanced Packaging Tool


## Cosas que faltan aprender
- Docker Swarm
- Namespaces


### Términos comunes en Docker Compose

falt aprender --scale