## Useful commands

### Containers

Container is the ecosystem in which we run an image

* run deamon in mac: restart docker desktop

* build container  + run docker image with port forwarding
  - docker run -p 8002:8002 xxxx/xxxx-fe:master_091218_113959_36

* build container with more memory
  - docker run -itd --shm-size=512m --name blabla

* pull an image and run a container:
  - sudo docker run -p 1880:1880 xxxxx/core:403_mongo_node_060718_145023_40
  - sudo HTTP_PROXY=http://xxxxxx:8080/ docker pull xxxxx/core:403_mongo_node_060718_145023_40

* build container + run docker
  - docker run --name IMAGE_NAME:VERSION IMAGE_ID
  - docker run -d --name IMAGE_NAME:VERSION IMAGE_ID
     [-d runs the container in detached mode, leaving the container running in the background,
	  -it interactive mode]

* run image, and instantiate new container:
  - docker run --rm -p 49160:8080 -d --name james unbuntu
  - docker run -d --rm -p 49160:8080 --name james unbuntu
  - docker run -d -p 8080:1880 48f419768e56 
   [ The -p flag redirects a public port to a private port inside the container,
	 -d runs the container in detached mode, leaving the container running in the background,
	 -it interactive mode]

* get docker ip
  - docker inspect --format '{{ .NetworkSettings.IPAddress }}' aoflow.dev

* list containers running
  - docker ps -a

* kill and delete container
  - docker rm -f CONTAINER_ID

* restart docker
  - docker container restart <CONTAINER_ID>

* stop docker
  - docker stop <CONTAINER_ID>

* stop and delete container
  - docker rm -f <CONTAINER_ID>

* get the external ip of a docker
   - docker inspect --format '{{ .NetworkSettings.IPAddress }}' aoflow.dev

* display the log of a running container
   - watch -n 5 docker container logs CONTAINER_ID

* dive into container command line
  - docker exec -it CONTAINER_ID bash


### Images

* pull an image:
  - sudo HTTP_PROXY=http://192.168.1.1xxxxx:3128/ docker pull xxxxx/core:403_mongo_node_060718_145023_40

* list all images available locally on my computer
  - docker images

* Delete image from computer
  - docker rmi IMAGE_ID  [--force]

* docker run .

* build container image from a docker file [ if you publish image on minikube run before: eval $(minikube docker-env) ]
  - sudo docker build --tag avraham-express-local:latest  . -f dockerFile
  [The -t flag lets you tag your image so it's easier to find later using the docker images command]

* tag image before publish
  - sudo docker tag avraham-express-local:v1 xxxxx/avraham-express:v1

* publish image
  - sudo docker push xxxxx/avraham-express:v1

* Attach docker
  - docker attach james

* Print app output:
  - docker logs -f <container id>

* admin console
  - docker-machine env --shell cmd default

* restart daemon in windows : docker-machine restart
  and then:docker-machine env default

* [Image]debug crashibg container, by investigating the image:
 -docker run -it --entrypoint /bin/bash $IMAGE_NAME -s

### Maintenance
* cleanup disk space
  - docker system df
  - docker system prune -a

* delete old volumes
    
![image](https://github.com/ah584d/wiki/assets/30211873/1fd9e299-2335-44a5-8d2a-052056b5a3ae)

![image](https://github.com/ah584d/wiki/assets/30211873/f94f4c61-330a-4ea1-8b7c-2a4a1466f48a)


### Troubleshooting

* error during connect: Get http://%2F%2F.%2Fpipe%2Fdocker_engine/v1.30/info: open //./pipe/docker_engine: The system cannot find the file specified. In the default daemon configuration on Windows,
 the docker client must be run elevated to connect.
 -  This error may also indicate that the docker daemon is not running.
