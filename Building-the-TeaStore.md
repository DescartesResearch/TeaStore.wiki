**This page is work-in-progress**

We are currently changing the TeaStore's build process to make it easier for third-parties to build it.

The TeaStore's build is split into two parts:
1. Building the Java WAR archives using Maven
1. Building the Docker containers

## 1. Building the Java WAR

The Java code is built using Maven. To build it, go to the TeaStore Git working directory root and run:
```bash
$ mvn clean install
```
This will create all utility JARs and TeaStore service WARs in the `target` directories of each utility and service. The WARs could be directly deployed on a Tomcat instance by following our instructions on how to [deploy the TeaStore on a Java application server](Getting-Started#deploy-the-teastore-in-java-application-servers).

## 2. Building the Docker Containers

The TeaStore has three utility and six service containers. Building the utility containers is optional. They are:
* `dockerbase`: The dockerbase container is the root container from which all service containers are derived. It bundles common libraries. You would typically want to rebuild this container if you intend to make changes to some of the TeaStore's libraries, such as the *registryclient* or JSON *entities*.
* `database`: A regular MariaDB database that comes pre-configured with the TeaStore database user and password. This is a trivial convenience container and we don't see much of a reason to rebuild it, since there is not much to change here in the first place.
* `docker.all`: An all-in-one container that bundles all TeaStore services in a single container. This container is mostly intended for new users to try out the TeaStore UI. Since you are thinking about rebuilding the TeaStore, you are well past this point and don't really need it anymore.

The container build order is as follows:
1. **(Optional)** Build the `dockerbase` container. It is the base container for all service containers and must be built first. However, the services are configured to base themselves off of the regular `dockerbase` from DockerHub, which is why you can skip building this container unless you changed the underlying TeaStore libraries bundled by it.
1. Build the service containers in any order.
1. **(Optional)** Build the `database` and/or `docker.all` containers, which shouldn't be necessary. You can just use the `database`from DockerHub.

### 2.1. (Optional) Building the dockerbase Container

As stated above, building the `dockerbase` container is optional and only needed if you intend to make changes to some of the TeaStores libraries, such as the *registryclient* or JSON *entities*. Otherwise, the services are pre-configured to just pull the latest `dockerbase` from DockerHub and base themselves off of that one.

First, build the container by running `docker build`. From the TeaStore Git working directory root, the command is as follows:
```bash
$ docker build -t teastore-dockerbase utilities/tools.descartes.teastore.dockerbase/
```

Next, edit the Dockerfiles of all services and utilities to use this new base container. To do so, exchange the `descartesresearch` group in the `FROM` line of each Dockerfile with the hostname of your private Docker registry. The easiest way to do this without missing any file is using the `sed` command. From the TeaStore Git working directory root run (replace `MYREGISTRY` with your registry's hostname):
```bash
$ sed -i "s|.*FROM descartesresearch/|FROM MYREGISTRY/|g" utilities/tools.descartes.teastore.*/Dockerfile
$ sed -i "s|.*FROM descartesresearch/|FROM MYREGISTRY/|g" services/tools.descartes.teastore.*/Dockerfile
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
