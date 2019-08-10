**`$ docker system prune -a`**

This will remove:
        - all stopped containers
        - all networks not used by at least one container
        - all images without at least one container associated to them
        - all build cache

`-a` option will remove images as well

**`docker system prune -f`** Do not prompt for confirmation

`-f` option will only remove stopped container

**`$ docker images`**

 List all images present



**`$ docker run hello-world`**

This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.(amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.


**`$ docker pull hello-world`**

Checks for updates in the already existing local image, if update found pulls it.
If image not present locally pulls the latest one.



**`$ docker ps`**

Shows currently running containers


**`$ docker ps -a`**

Shows all containers whether running or not


**`$ docker run -d hello-world`**

-d option executes a container such that it returns the terminal immediately. It is mostly used with servers like Jenkins that keeps hold the terminal an we cannot run any other command in the same terminal. but using -d option the server container can run in the background and we can use the same terminal.


**`docker run -t ubuntu`**

Creates an ubuntu container with output terminal attached. The terminal is typically at the root directory. Note that if we enter any command in the terminal (like `pwd`, `date`, `ls -ltr` etc ) it won't show any output because the container is started with output only and not with any provision to take input. Press `Cntrl + C` to come out of the terminal. It won't stop the container though.


**`docker run -it ubuntu`**

Create Ubuntu container with input-output attached. The terminal can now be used as a normal shell.

**`docker stop containerID`**

Stops container with specified container ID


**`docker stop containerName`**

Stops container with specified container name


**`docker logs containerName`**

Displays container output in console


**`docker rm containerName`**

Even after the container is stopped it is still listed in table of `docker ps -a`. Using the `rm` command the container can be removed from the table also.

**`docker rmi imageName`**

Deletes an image

**`docker run --name=myContainerName ubuntu`**

Creates an ubuntu container with name myContainerName 

**`docker run --entrypoint=date --name=my_container ubuntu`**

Creates an ubuntu container with name my_container that executes `date` command as soon as its up


### Port mapping

For port mapping use _-p hostPort:ContainerPort_

**`docker run -p 8050:80 nginx`**

Creates a container of nginx server that runs in port 80 inside docker but is exposed to port 8050 in the host machine.
So we can validate if the server is running properly using url http://localhost:8050/ in the host machine. It will hold the terminal.


**`docker run -d -p 8090:80 nginx`**

It wont hold the terminal due to `-d` option.


### Volume Mapping

For volume mapping use _-v host-directory:container-directory_ 

**`docker run -it -v C:\Users\sandeep\DockerFiles:/usr/home/sandeepsDocker ubuntu`**

This will create a directory /usr/home/sandeepsDocker inside the container. If we create a file inside this container (say using `echo "Some random text" > ReadMe.txt` ), the file would also be available in the host directory. Also, if we add any file in host directory that would be available in the mapped container directory. Shared drive access might be needed in Windows


### Creating Network

**`docker network create my-network`**

Here my-network is name of the network created.


**`docker run -d --network=my-network --name=my-server nginx`**

The server nginx registered to my-network with container name my-server


**`docker run -it -network=my-network ubuntu`**

Here ubuntu container is registered with my-network and executing in interactive mode so that we can try commands like `ping my-server`, `wget my-server`


## Dockerfile

It is a file used to create a new image from some base image. Its name must be Dockerfile. It also specified some other attributes of the new image as mentioned below:

`FROM image` //Image used as base image, very first command in dockerfile.

`ADD /my/host/Test.java /my/image/Test.java` //Adds files from host to image

`RUN apt-get install java` //Runs any given command - useful to install softwares, creating directories etc

`ENV JAVA_HOME=/home/path` //Sets environment variable in the image

`WORKDIR /home/usr/any/path` //Sets a default working directory. We should avoid root directory

`EXPOSE 8050` //Exposes a port of your application

`ENTRYPOINT date` //Command to be executed once a container is created from this image

`#Comments`  //Commenting a line


### Building image from Dockerfile

Navigate to the directory that contains Dockerfile

**`docker build -t=my-dockerhub-id/image-name .`**

Builds a Docker image with name my-dockerhub-id/image-name. The dot at the end signifies that location of Dockerfile is current directory.

Now the image can run as a container using following command:

**`docker run my-dockerhub-id/image-name`**

**Example: creating a parameterized image using Dockerfile**

_Dockerfile:_

> FROM alpine

> RUN apk add openjdk8

> WORKDIR /home/sandeep/

> ADD Test.java Test.java

> ENV PATH=$PATH:/usr/lib/jvm/java-1.8-openjdk/bin

> ENTRYPOINT javac Test.java && java Test **$VAR**

Here `$VAR` is runtime parameter that can be passed while running the container out of image. The program Test.java should be written in a way to handle it.

_Creating image from this Dockerfile:_    `docker build -t=my-docker-id/image-name .`


_Passing parameter while creating container:_  **`docker run -e VAR=5 my-docker-id/image-name`**

The modifier `-e variable-name=variable-value` is used to pass runtime parameter to the container.


**NOTES:**
1. Its recommended that while creating image from Dockerfile, in host machine navigate to the directory that contains Dockerfile.
2. Typically before providing any command it is better to set working directory other than root. In this case container of the image would be at the working directory if opened in interactive mode.
3. If image is created with some entry point in Dockerfile and if we want to inspect its container using `-it` command then mush override its entry point using `--entrypoint=/bin/sh` . Example: `docker run -it --entrypoint=/bin/sh sethisandeepsethi/hello-world-date`

## Pushing an local image to Docker Hub

**`docker login`** 

Logs into docker hub account

**`docker push my-docker-id/local-image-name:tag-v0.1`**

Pushes the local image to dockerhub after user logs in. Here tag is optional. By default it is latest


