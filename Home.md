The objective of this tutorial is to describe step by step how to create a GraphQL API using **Docker**, **PostgreSQL** and **Postgraphile**. It has been developed and tested on:
* Linux
* Windows Pro
* Windows Home

A the end of this tutorial, you will have a GraphQL API exposing data from a PostgreSQL database, both running locally on your machine in separate Docker containers.

![Architecture](https://github.com/alexisrolland/docker-postgresql-postgraphile/blob/master/doc/architecture.png)

# Requirements
Install Docker and Docker Compose on your machine if you don't already have it:
* [Install Docker and Docker Compose on Linux](#install-docker-and-docker-compose-on-linux)
* [Install Docker on Windows Pro](#install-docker-on-windows-pro)
* [Install Docker on Windows Home](#install-docker-on-windows-home)

## Install Docker and Docker Compose on Linux
### Docker
Add the Docker repository to your Linux repository. Execute the following commands in a terminal window.
```shell
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

Install Docker Community Edition.
```shellsession
$ sudo apt-get update
$ sudo apt-get install docker-ce
```

Add your user to the docker group to setup its permissions. **Make sure to restart your machine after executing this command.**
```shell
$ sudo usermod -a -G docker <username>
```

Test your Docker installation. Executing the following command will automatically download the `hello-world` Docker image if it does not exist and run it.
```shell
$ docker run hello-world
```

Remove the `hello-world` image once you're done.
```shell
$ docker image ls
$ docker rmi -f hello-world
```

### Docker Compose
Docker Compose helps you to run a network of several containers at once thanks to configuration files instead of providing all arguments in the command line interface. It makes it easier to manage your containers as command lines can become very long and unreadable due to the high number of arguments.

Execute the following command in a terminal window.
```shell
$ sudo apt install docker-compose
```

## Install Docker on Windows Pro
### Docker Desktop for Windows
Install Docker Community Edition for Windows from the following the URL: [Docker Desktop for Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows). Just follow the default installation settings. It comes automatically with Docker Compose.

## Install Docker on Windows Home
### Docker Toolbox for Windows
Install Docker Toolbox for Windows from the following the URL: [Docker Toolbox for Windows](https://docs.docker.com/toolbox/overview).  Just follow the default installation settings. It comes automatically with Docker Compose.

# Next
For the next step of the tutorial, you can proceed in two ways. You can configure and run your containers manually using the CLI or you can run them using Docker Compose which is my preferred approach:
* ### [Run Containers Using Command Line Interface](https://github.com/alexisrolland/docker-postgresql-postgraphile/wiki/Run-Containers-Using-Command-Line-Interface)
* ### [Run Containers Using Docker Compose](https://github.com/alexisrolland/docker-postgresql-postgraphile/wiki/Run-Containers-Using-Docker-Compose)