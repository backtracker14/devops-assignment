# Docker Task

## Read about Docker: what it is, use cases, and basic commands.	

**1. What it is:** \
Docker is a software that allows you to build, test, and deploy applications fast. It packages software into containers that include everything the software needs to run on any machine/environment. It solves the issue of programs running fine on machine but not yours.

**2. Use cases:**
1. Consistency: your application will work on any machine because the container is identical across all environments.
2. Scaling: due to Docker’s portability and lightweight nature it becomes easy to dynamically manage workloads, scaling up or down applications and services as business needs change.
3. Running more workloads: using Docker lightweight container architecture allows you to use more of your capacity with fewer resources, making it more cost-effective.

**3. Basic commands:**
1. Docker build: builds an image from a Dockerfile.
2. Docker pull: download an image from a registry (like Docker Hub).
3. Docker run: start a new container from an image.
4. Docker ps: list containers running currently.
5. Docker stop: stop a running container.
6. Docker push: upload an image to a registry.

## 2. Create a Dockerfile for a Tomcat Docker image, deploy a sample WAR in it, and push it to a Docker registry.

**On Dockerhub repo:** https://hub.docker.com/r/mohd51/my-tomcat-app

**Source code:** on this github repo: https://github.com/backtracker14/docker-assignment

To pull and run this image: 

```bash 
docker pull mohd51/my-tomcat-app 
docker run -p 8080:8080 mohd51/my-tomcat-app
```

## 3.	Run Nginx and PostgreSQL as Docker containers.
**Nginx:** docker run -d --name my-nginx -p 80:80 nginx \
**PostgreSQL:** docker run -d --name my-postgres -e POSTGRES\_PASSWORD=m51prosoft postgres



