# Containers WorkShop 2021

Various members of the CEMAC team attended the ARCHER 2 containers workshop in July 2021.

Here's a quick start guide from that tutorial

## Set Up

* Installation of docker and sigularity are out lined [here](
https://epcced.github.io/2021-07-28_Containers_Online/setup.html)

# Day 1 Containers

The course outline is found [here](https://epcced.github.io/2021-07-28_Containers_Online/)

**Why use containers?** - main point is reproducibility with software i.e.
* time goes by and dependencies break
* missing bits of documentation
* systems no longer exist with software stack
* cloud system no longer have access to


## [Docker command line](https://epcced.github.io/2021-07-28_Containers_Online/02-meet-docker/index.html)

To not have to run as sudo look [here](https://docs.docker.com/engine/install/linux-postinstall/)

Once docker is installed

Start the docker engine

```bash
dockerd
```

check commands work

```bash
docker --version
docker container ls
docker container --help
docker container ls --help  
docker build --help
```

## hello world example

```bash
docker container ls
docker pull hello-world
docker container ls
docker run hello-world
```

## [Running a linux container](https://epcced.github.io/2021-07-28_Containers_Online/03-running-containers/index.html)

You don't have to bother with `pull` command `docker run` will do this if the container isn't found locally e.g.

```bash
docker run alpine
```

we can get the container to print its os info or print hello world

```bash
docker run alpine cat /etc/os-release
docker run alpine echo 'Hello World'
```
**note the speed of this compared to a VM**

we can also run this **interactively**

```bash
docker run -it alpine sh
```

you can run various linux commands now and and run `exit` to stop

## [Finding Containers on docker hub](https://epcced.github.io/2021-07-28_Containers_Online/04-docker-hub/index.html)

Owned by docker team:

```bash
# docker pull CONTAINER:TAG
docker pull python:3.8
```

Docker hub community space (check the containers are legit before downloading)

```bash
# docker pull OWNER/CONTAINER:TAG
docker pull rocker/tidyverse:3.6.1
```

## Tidying up

### Check whats Running

```bash
# running
docker ps
# run recently and get list of recent exited containers
docker container ls --all
```

### remove exited container

```bash
# single container
docker container rm <container ID>
# tidy all
docker container prune
```

Now we can remove images (if you've not done the steps above you may get an error)

```bash
# get image id
docker image ls
docker image rm <image id>
```
