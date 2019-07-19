**This page is work-in-progress**

We are currently changing the TeaStore's build process to make it easier for third-parties to build it.

The TeaStore's build is split into two parts:
1. Building the Java WAR archives using Maven
1. Building the Docker containers

# Setup a TeaStore development environment using Docker
This section describes our recommended setup to develop the TeaStore.
You will at least need the following software:

- Working Maven installation
- Docker
- Git

1. If not already done, use the following command to clone the repository:

```bash
$ git clone https://github.com/DescartesResearch/TeaStore.git
```

2. Open the local project with a code editor of your choice
3. After you are finished with your changes, build the whole project using the following command:

```bash
$ mvn clean install
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Alternatively, if you want to skip the tests to shorten build time use the following:

```bash
$ mvn clean install -DskipTests
```

4. To build all docker images in one go we provide a simple script found under `examples/docker_build.sh`.
For more details on building the TeaStore, see [Building the TeaStore](#building-the-teastore).
The script can be used as follows:
```bash
$ cd examples/
$ ./docker_build.sh -r some-registry-name
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Changing directory to the `examples/` folder is important, since the script uses relative paths.

5. To deploy all services at once, we strongly recommend the use of docker-compose.
We provide some sample docker-compose files found under `examples/docker/docker-compose_default.yaml` and `examples/docker/docker-compose_kieker.yaml`. 
See [Run the TeaStore using Docker Compose](Getting-Started#3-run-the-teastore-using-docker-compose) for more information regarding docker-compose. 
Assuming you want the "default" setup, run the following command:
```bash
$ docker-compose -f .examples/docker/docker-compose_default.yaml up -d
```

6. Access the WebUI under [http://localhost:8080/tools.descartes.teastore.webui/](http://localhost:8080/tools.descartes.teastore.webui/)


# Directory Structure

We structure all projects in the following categories
(and corresponding directories):

* _services_: all services build to WARs, they are deployed on an application
  server (Tomcat 8.5 in the dev environment)
    * _tools.descartes.teastore.webui_: WebUI Service
    * _tools.descartes.teastore.auth_: Authentication Service
    * _tools.descartes.teastore.recommender_: Recommender Service
    * _tools.descartes.teastore.persistence_: Persistence Provider Service
    * _tools.descartes.teastore.image_: Image Provider Service
    * _tools.descartes.teastore.registry_: Registry
* _interfaces_: build to Jars, services depend on them
    * _tools.descartes.teastore.entities_: Entities that are passed between
      services
* _utilities_: build to Jars, services depend on them
    * _tools.descartes.teastore.registryclient_: Common client logic for
      communicating with the registry, client side load balancer, and default REST endpoints and clients
    * Utilities for Docker images and image creation include the database Docker image at _tools.descartes.teastore.database_, the base Docker image at _tools.descartes.teastore.dockerbase_, the combined Docker image at _tools.descartes.teastore.docker.all_, and a memory configurator utility for Docker at _tools.descartes.teastore.dockermemoryconfigurator_. The use of these projects is optional.
    * Utility projects for the Kieker instrumentation include _tools.descartes.teastore.kieker_, which contains the base image for instrumented services, and _tools.descartes.teastore.kieker.rabbitmq_, which contains the Docker image for our Kieker monitoring data aggregator. The use of these projects is optional.


# Building the TeaStore

## 1. Building the Java WAR

The Java code is built using Maven. To build it, go to the TeaStore Git working directory root and run:
```bash
$ mvn clean install
```
This will create all utility JARs and TeaStore service WARs in the `target` directories of each utility and service. The WARs could be directly deployed on a Tomcat instance by following our instructions on how to [deploy the TeaStore on a Java application server](Getting-Started#deploy-the-teastore-in-java-application-servers).

## 2. Building the Docker Containers

The TeaStore has three utility and six service containers. Building the utility containers is optional. They are:
* `dockerbase`: The dockerbase container is the root container from which all service containers are derived. It bundles startup scripts and common libraries that are not built into the WARs. You would typically want to rebuild this container if you intend to make changes to the startup scripts or database connector JARs.
* `database`: A regular MariaDB database that comes pre-configured with the TeaStore database user and password. This is a trivial convenience container and we don't see much of a reason to rebuild it, since there is not much to change here in the first place.
* `docker.all`: An all-in-one container that bundles all TeaStore services in a single container. This container is mostly intended for new users to try out the TeaStore UI. Since you are thinking about rebuilding the TeaStore, you are well past this point and don't really need it anymore.

The container build order is as follows:
1. **(Optional)** Build the `dockerbase` container. It is the base container for all service containers and must be built first. However, the services are configured to base themselves off of the regular `dockerbase` from DockerHub, which is why you can skip building this container unless you changed the common TeaStore startup scripts.
1. Build the service containers in any order.
1. **(Optional)** Build the `database` and/or `docker.all` containers, which shouldn't be necessary. You can just use the `database`from DockerHub.

### 2.1. (Optional) Building the dockerbase Container

As stated above, building the `dockerbase` container is optional and only needed if you intend to make changes to the common startup scripts or database connector JARs. Otherwise, the services are pre-configured to just pull the latest `dockerbase` from DockerHub and base themselves off of that one.

First, build the container by running `docker build`. From the TeaStore Git working directory root, the command is as follows (replace `MYREGISTRY` with your registry's hostname):
```bash
$ docker build -t MYREGISTRY/teastore-base utilities/tools.descartes.teastore.dockerbase/
```

Next, edit the Dockerfiles of all services and utilities to use this new base container. To do so, exchange the `descartesresearch` group in the `FROM` line of each Dockerfile with the hostname of your private Docker registry. The easiest way to do this without missing any file is using the `sed` command. From the TeaStore Git working directory root run (replace `MYREGISTRY` with your registry's hostname):
```bash
$ sed -i "s|.*FROM descartesresearch/|FROM MYREGISTRY/|g" */tools.descartes.teastore.*/Dockerfile
```

### 2.2. Building the Service Containers

Building the service containers is as easy as running `docker build` for each of the services. To do this quickly, run the following line from the TeaStore Git working directory root (replace `MYREGISTRY` with your registry's hostname):
```bash
$ for f in services/tools.descartes.teastore.*/Dockerfile; do p=$(echo $f | sed "s|/Dockerfile||"); t=MYREGISTRY/teastore-$(echo $p | sed "s|\S*descartes.teastore.||"); docker build -t $t $p/; done
```

### 2.1. (Optional) Building the database and docker.all Containers

You shouldn't need to build these containers, as `docker.all` is usually not needed at all and as the `database` container can just be pulled from DockerHub as is. In case you do need to build them just run:

```bash
$ docker build -t teastore-db utilities/tools.descartes.teastore.database/
$ docker build -t teastore-all utilities/tools.descartes.teastore.docker.all/
```