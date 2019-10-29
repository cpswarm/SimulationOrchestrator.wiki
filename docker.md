# How to install Docker on Linux

## 1. Setting up

### Create a Docker Hub account

This will allow you to use the pre-made CPSwarm Docker images.

Visit [https:/hub.docker.com/signup](https://hub.docker.com/signup), create an account and send your Docker ID to davide.conzon@linksfoundation.com so he can add you to the CPSwarm organisation.

### Install Docker Engine

As it may already available, test to see if Docker is installed on your system:

 ``` bash
docker -v
 ```

Ideally you should have at least Docker version 1.13.1. Other information about your Docker configuration may be obtained using:

 ``` bash
docker version
 ```

And:

``` bash
docker info
```

If you do not have Docker installed, follow the guide [Get Docker Engine - Community for Ubunt](https://docs.docker.com/install/linux/docker-ce/ubuntu)

### Test Docker Engine 

``` bash
sudo docker run hello-world
``` 

Add your user to the Docker group

``` bash
sudo usermod -aG docker $USER
``` 

Activate the changes to groups in the current terminal

``` bash
newgrp docker
```

Note: to activate the changes in the system environment, log out of your session completely and then log back in.

Test Docker Engine again without sudo

``` bash
docker run hello-world
```

Log Docker in to Docker Hub

``` bash
docker login
```

You will have to provide your Docker Hub username and password.