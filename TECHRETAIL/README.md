# TechRetail - Docker Swarm en AWS

## Descripción

Este proyecto implementa un clúster Docker Swarm desplegado en instancias EC2 de AWS, con el objetivo de garantizar alta disponibilidad, escalabilidad y resiliencia del sistema ante fallos.


## Infraestructura en AWS

* 3 instancias EC2 (Ubuntu)

  * 1 nodo Manager
  * 2 nodos Worker
* Comunicación mediante red privada (172.x.x.x)
* Acceso público mediante IP elástica/dinámica


## Arquitectura del sistema

Servicios desplegados:

* Frontend → Nginx (puerto 80)
* Backend → Node.js
* Base de datos → MySQL
* Cache → Redis
* Visualizador → Docker Swarm Visualizer (puerto 8080)


## Despliegue

### Inicialización del clúster

```bash
docker swarm init --advertise-addr <IP_MANAGER>
```

### Unión de nodos Worker

```bash
docker swarm join --token <TOKEN> <IP_MANAGER>:2377
```

### Despliegue del stack

```bash
docker stack deploy -c docker-compose.yml techretail
```


## Acceso al sistema
```bash
curl ifconfig.me
```
* Frontend: http://18.220.255.159
* Visualizer: http://18.220.255.159:8080


## Seguridad

Se utilizó Docker Secrets para proteger credenciales:

```bash
docker secret create db_password -
```


## Alta disponibilidad

Se verificó simulando la caída de un nodo:
```bash
docker service ls
```
```bash
docker service ps techretail_frontend
```
```bash
docker service scale techretail_frontend=5
docker service ps techretail_frontend
```
```bash
docker node update --availability drain WORKER1-GARCIA
docker service ps techretail_frontend
```



```bash
docker service logs techretail_backend --tail 10
```

```bash
docker node update --availability active WORKER1-GARCIA
```

Resultado:

* Redistribución automática de réplicas
* Servicio continuó activo


## Escalabilidad

```bash
docker service scale techretail_frontend=5
```

