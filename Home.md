# Requirements
Following tutorial has been developped and tested on a virtual machine running **Linux Ubuntu 18.04 LTS**.

# Install Docker
In order to install Docker, open a terminal window and run the following commands. First we need to add Docker repository to your Linux repository:
```
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

Install Docker Community Edition:
```
$ sudo apt-get update
$ sudo apt-get install docker-ce
```

Add your user to the docker group to setup permissions:
```
$ sudo usermod -a -G docker <username>
```

Test your Docker installation:
```
$ docker run hello-world
```

Remove the `hello-world` image:
```
$ docker image ls
$ docker rm -fv hello-world
```

# Run PostreSQL Docker image
Open a terminal window and run the following commands to download a lightweight [PostgreSQL docker image](https://hub.docker.com/_/postgres/) based on [alpine](https://hub.docker.com/_/alpine/):
```
$ docker pull postgres:alpine
```

Next we will run a Docker container using the `postgres:alpine` image. Note we want to preserve the database and data which we will create in the container so that we can stop and restart it without losing our work. To do so run the Docker image with the following parameters:
```
$ docker run --name dq-psql -v /home/<user>/<project>/postgresql/data:/var/lib/postgresql/data -e POSTGRES_PASSWORD=1234 -p 5432:5432 -d postgres:alpine
```
**Parameters description:**
* **--name**: name of the container.
* **-v**: stands for volume, mapping between the project folder on your host machine and the postgreSQL folder in your container `host_folder:container_folder`. All the files generated in the `container_folder` will be copied in the `host_folder` so that you can retrieve your data when restarting the container.
* **-e**: password of the `postgres` database user.
* **-p**: stands for port, mapping between the port of your host machine and the port of your container `host_port:container_port`.
* **-d**: run the container as a deamon.
* **postgres:alpine**: name of the Docker image we want to use.

# Create PostgreSQL database
In order to connect to our `postgres` container and create the database, we need to install the `psql` client:
```
$ sudo apt-get install postgresql-client-common
$ sudo apt-get install postgresql-client
```

# Run Postgraphile Docker image
Open a terminal window and run the following commands to download [Postgraphile docker image](https://hub.docker.com/r/graphile/postgraphile/)
```
$ docker pull graphile/postgraphile
$ docker run graphile/postgraphile
```