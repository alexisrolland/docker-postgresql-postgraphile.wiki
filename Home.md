# Requirements
Following tutorial has been developped and tested on a virtual machine running **Linux Ubuntu 18.04 LTS**

# Install Docker
Open a terminal window and run the following commands:
```
# Add Docker to your Linux repository
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Install Docker Community Edition
$ sudo apt-get update
$ sudo apt-get install docker-ce

# Add your user to docker group to have proper permissions
$ sudo usermod -a -G docker <username>
```