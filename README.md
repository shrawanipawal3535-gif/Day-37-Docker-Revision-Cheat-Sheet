# Day-37-Docker-Revision-Cheat-Sheet

## Registry & Login

|Task| Command|
|-----|-----|
|Log in to Docker Hub|docker login|
|Push image to registry|docker push user/image:tag|
|Pull image from registry|docker pull user/image:tag|


## Container Lifecycle
Create, start, stop, and remove containers.

|Task| Command|
|-----|-----|
|Run container|docker run nginx|
|Run container in detached|docker run -d nginx|
|Run in interactive shell|docker run -it ubuntu bash|
|Run in name|docker run -d nginx --name my-nginx|
|Run with port mapping|docker run -p 8080:80 nginx|
|Run with environment variable|docker run -e NODE_ENV=production my app|
|Mount a volume|docker run -v /host:/container image|
|Start a stopped container|docker start container_id|
|Show only IDs|docker ps -q|
|stop a container|docker stop container_id|
|Restart a container|docker restart container_id|
|Remove a stopped container|docker container prune|
|Force remove a running container|docker rm -f container_id|
|Kill a container|docker kill container_id|
|Pause a running container|docker pause container_id|
|Unpause a container|docker unpause container_id|
|stop multiple container|docker stop c1 c2|
|Stop all running container|docker stop $(docker ps -q)|
|Remove all containers|docker rm $(docker ps -aq)|
|Remove container|docker rm container_id|


## Container Inspection
Monitor and inspect running containers.

|Task| Command|
|----|---------|
|List running containers|docker ps|
|List all containers|docker ps -a|
|View container logs|docker logs container_id|
|Follow log output|docker logs -f container_id|
|Detailed container info|docker inspect container_id|
|List running processes|docker top container_id|
|Live resource usage|docker stats|
|Filesystem changes|docker diff container_id|
|Port bindings|docker port container_id|

## Images
Pull, build, and manage Docker images.

|Task| Command|
|----|---------|
|List images|docker images|
|pull image|docker pull nginx|
|Build image|docker build -t my-app:latest .|
|Tag image|docker tag my-app:latest myrepo/my-app:v1.0|
|Remove image|docker rmi image_id|
|Remove unused images|docker image prune|
|Remove all unused images|docker image prune -a|
|Remove all images|docker rmi $(docker images -q)|
|Inspect image|docker image inspect image_id|
|Push image to registry|docker push myrepo/my-app:v1.0|

## Volumes
|Task|Commands|
|----|---------|
|Create a named volume|docker volume create vol|
|List volumes|docker volume ls|
|Volume Inspect|docker volume inspect vol|
|Remove a volume|docker volume rm vol|
|Remove unused volumes|docker volume prune|
|Remove all unused volumes|docker volume prune -a|

## Networks

|Task|Commands|
|----|---------|
|Create a network|docker network create net|
|List networks|docker network ls|
|Network inspect|docker network inspect net|
|Remove a network|docker network rm net|
|Connect container to network|docker network connect net container|
|Disconnect from network|docker network disconnect net container|
|Run container on network|docker run --network net image|
|Remove unused networks|docker network prune|

## Docker Compose

|Task|Commands|
|----|---------|
|Create and start services|docker compose up|
|Start in background|docker compose up -d|
|Stop and remove services|docker compose down|
|Build service image|docker compose build|
|List running services|docker compose ps|
|View service logs|docker compose logs|
|Follow logs for a service|docker compose logs -f service|
|Shell into running service|docker compose exec service sh|
|Pull service images|docker compose pull|
|Restart all services|docker compose restart|

## System & Cleanup

|Task|Commands|
|----|---------|
|Show Docker disk usage|docker system df|
|Remove unused data|docker system prune|
|Remove all unused data|docker system prune -a|
|Remove dangling images|docker image prune|
|Remove all unused images|docker image prune -a|
|Remove stopped containers|docker container prune|
|Remove unused volumes|docker volume prune|
|Remove unused networks|docker network prune|

## Exec & Copy

|Task|Commands|
|----|---------|
|Open bash shell|docker exec -it container_id bash|
|Open sh shell|docker exec -it container_id sh|
|Attach to running container|docker attach container|













