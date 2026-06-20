# Comandos para iniciar contenedores

---
## Docker Network
Comando para iniciar la red interna en la que se comunicarán los contenedores
````bash
docker network create --subnet 192.168.26.0/24 --gateway 192.168.26.1 petnet
````
---
## MySQL Server
Comando para iniciar la base de datos 
````bash
docker run `
--name mysqlserver `
-e MYSQL_ROOT_PASSWORD=abc123 `
--network petnet `
-d mysql:8.0
````

---
## Microservice Config

### Comando para construir la imagen del microservicio Config
````bash
docker build -t microserviceconfig:1.0.0 .\microserviceconfig
````


### Comando para iniciar el microservicio Config
````bash
docker run --name config `
--network petnet `
-d microserviceconfig:1.0.0
````

### Comando para probar la configuración del microservicio dentro del contenedor docker
````bash
docker exec config curl -s http://localhost:7777/microservicepet/default
````

---
## Microservice Eureka

### Comando para construir la imagen del microservicio Eureka
````bash
docker build -t microserviceeureka:1.0.0 .\microserviceeureka
````

### Comando para iniciar el microservicio Eureka
````bash
docker run --name eureka `
--network petnet `
-d microserviceeureka:1.0.0
````

### Comando para validar las aplicaciones registradas en Eureka dentro del contenedor docker
````bash
docker exec eureka curl -s http://localhost:9999/eureka/apps
````
----

## Microservice Pet

### Comando para construir la imagen del microservicio pet
````bash
docker build -t microservicepet:1.0.0 .\microservicepet
````

### Comando para iniciar el microservicio Pet
````bash
docker run --name pet `
-e DB_IP=mysqlserver `
-e DB_PORT=3306 `
-e DB_NAME=petapp `
-e EUREKA_IP=eureka `
-e CONFIG_IP=config `
--network petnet `
-d microservicepet:1.0.0
````
### Comando para revisar los logs dentro del contenedor docker
````bash
docker logs pet | findstr Started
````

### Comando para validar el funcionamiento del microservicio pet dentro del contenedor docker
````bash
docker exec pet curl -s http://localhost:9091/pet
````

---
## Microservice Adopter

### Comando para construir la imagen del microservicio adopter
````bash
docker build -t microserviceadopter:1.0.0 .\microserviceadopter
````
### Comando para crear el contenedor adopter
````bash
docker run --name adopter `
-e DB_IP=mysqlserver `
-e DB_PORT=3306 `
-e DB_NAME=petapp `
-e EUREKA_IP=eureka `
-e CONFIG_IP=config `
--network petnet `
-d microserviceadopter:1.0.0
````
### Comando para revisar los logs dentro del contenedor docker
````bash
docker logs adopter | findstr Started
````

### Comando para validar el funcionamiento del microservicio adopter dentro del contenedor docker
````bash
docker exec adopter curl -s http://localhost:9092/adopter
````

---
## Microservice Adoption Request

### Comando para construir la imagen del microservicio adopter
````bash
docker build -t microserviceadoptionrequest:1.0.0 .\microserviceadoptionrequest
````
### Comando para crear el contenedor adoptionrequest
````bash
docker run --name adoptionrequest `
-e DB_IP=mysqlserver `
-e DB_PORT=3306 `
-e DB_NAME=petapp `
-e EUREKA_IP=eureka `
-e CONFIG_IP=config `
--network petnet `
-d microserviceadoptionrequest:1.0.0
````
### Comando para revisar los logs dentro del contenedor docker
````bash
docker logs adoptionrequest | findstr Started
````

### Comando para validar el funcionamiento del microservicio adopter dentro del contenedor docker
````bash
docker exec adoptionrequest curl -s http://localhost:9093/adoption
````

### Comando para validar las aplicaciones registradas en Eureka dentro del contenedor docker
````bash
docker exec eureka curl -s http://localhost:9999/eureka/apps | findstr "<name>"
````

---
## Microservice Gateway
Este servicio es el único que está expuesto a la red local en el puerto 8888

### Comando para construir la imagen del microservicio gateway
````bash
docker build -t microservicegateway:1.0.0 .\microservicegateway
````
### Comando para crear el contenedor gateway
````bash
docker run `
-p 8888:8888 --name gateway `
-e EUREKA_IP=eureka `
-e CONFIG_IP=config `
--network petnet `
-d microservicegateway:1.0.0
````


### Comando para revisar los logs dentro del contenedor docker
````bash
docker logs gateway | findstr Started
````

### Comandos para validar el funcionamiento del gateway

#### Comando para obtener todas las mascotas

````bash
docker exec gateway `
curl --request GET \
  --url http://localhost:8888/pet
````
