# Dockerized continuous integration

## Docker Engine
[Docker Engine](https://docs.docker.com/engine/installation/) is required to build and run docker images.  
[Docker Compose](https://docs.docker.com/compose/install/) makes Dockerfile management easier and is required to run docker-compose files.  

Test bench uses a Jenkins slave container to launch specific testing containers. The slave container has access to the host machines Docker socket.

## Sequence diagram
![](http://i.imgur.com/Au9rMEM.png)

![](http://i.imgur.com/MOsl1yc.png)