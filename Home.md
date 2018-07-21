# Requirements
Following tutorial has been developped and tested on a virtual machine running **Linux Ubuntu 18.04 LTS**

# Install Docker
Open a terminal window and run the following commands to install Docker.

```
# Add Docker to your Linux repository
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Install Docker Community Edition
$ sudo apt-get update
$ sudo apt-get install docker-ce

# Add your user to the docker group to setup permissions
$ sudo usermod -a -G docker <username>

# Test your Docker installation
$ docker run hello-world

# Remove the hello-world image
$ docker image ls
$ docker rm -f 2cb0d9787c4d
```

# Run PostreSQL Docker Image
Open a terminal window and run the following command to download a lightweight [PostgreSQL docker image based](https://hub.docker.com/_/postgres/) on [alpine](https://hub.docker.com/_/alpine/)
```
$ docker pull postgres:alpine
$ docker run postgres:alpine
```

# Run PostreSQL Docker Image
Open a terminal window and run the following command to download a lightweight [PostgreSQL docker image](https://hub.docker.com/_/postgres/) based on [alpine](https://hub.docker.com/_/alpine/)
```
$ docker pull postgres:alpine
$ docker run postgres:alpine
```

# Run Postgraphile Docker Image
Open a terminal window and run the following command to download [Postgraphile docker image](https://hub.docker.com/r/graphile/postgraphile/)
```
$ docker pull graphile/postgraphile
$ docker run graphile/postgraphile
```
