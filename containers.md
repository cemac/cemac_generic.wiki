# Containers WorkShop 2021

Various members of the CEMAC team attended the ARCHER 2 containers workshop in July 2021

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
