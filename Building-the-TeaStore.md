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
* `dockerbase`: The dockerbase container is the root container from which all service containers are derived. It bundles common libraries. You would typically want to rebuild this container if you intend to make changes to some of the TeaStores libraries, such as the *registryclient* or JSON *entities*.
* `database`: A regular MariaDB database that comes pre-configured with the TeaStore database user and password. This is a trivial convenience container and we don't see much of a reason to rebuild it, since there is not much to change here in the first place.
* `docker.all`: An all-in-one container that bundles all TeaStore services in a single container. This container is mostly intended for new users to try out the TeaStore UI. Since you are thinking about rebuilding the TeaStore, you are well past this point and don't really need it anymore.

The container build order is as follows:
1. **(Optional)** Build the `dockerbase` container. It is the base container for all service containers and must be built first. However, the services are configured to use the regular `dockerbase` from DockerHub, which is why you can skip building this container unless you changed the underlying TeaStore libraries bundled by it.