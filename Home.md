# Introduction
The objective of this tutorial is to describe step by step how to create a GraphQL API using **Docker**, **PostgreSQL** and **Postgraphile**. It has been developed and tested on a virtual machine running **Linux Ubuntu 18.04 LTS**.

A the end of this tutorial, you will have a GraphQL API exposing data from a PostgreSQL database, both running locally on your machine in separate Docker containers.

![Architecture](https://github.com/alexisrolland/docker-postgresql-postgraphile/blob/master/doc/architecture.png)

# Requirements
## Install Docker
Add the Docker repository to your Linux repository. Execute the following commands in a terminal window.
```shellsession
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
```shellsession
$ sudo usermod -a -G docker <username>
```

Test your Docker installation. Executing the following command will automatically download the `hello-world` Docker image if it does not exist and run it.
```
$ docker run hello-world
```

Remove the `hello-world` image once you're done.
```
$ docker image ls
$ docker rmi -f hello-world
```

## Install Docker Compose
Docker Compose helps you to run a network of several containers at once thanks to configuration files instead of providing all arguments in the command line interface. It makes it easier to manage your containers as command lines can become very long and unreadable due to the high number of arguments.

Execute the following command in a terminal window.
```shellsession
$ sudo apt install docker-compose
```

# Next
For the next step of the tutorial, you can proceed in two ways. You can configure and run your containers manually using the CLI or you can run them using Docker Compose which is my preferred approach:
### [Run Containers Using Command Line Interface](https://github.com/alexisrolland/docker-postgresql-postgraphile/wiki/Run-Containers-Using-Command-Line-Interface)
### [Run Containers Using Docker Compose](https://github.com/alexisrolland/docker-postgresql-postgraphile/wiki/Run-Containers-Using-Docker-Compose)
### [Test GraphQL API](https://github.com/alexisrolland/docker-postgresql-postgraphile/wiki/Test-GraphQL-API)