To get started, we recommend running the TeaStore in an environment of your choice. We offer three ways of deploying and running the TeaStore:

* [Run TeaStore Container(s) using Docker](#run-teastore-containers-using-docker) (Recommended)
  * Run as a Single Container
  * Run as Multiple Single Service Containers
  * Run the TeaStore using Docker Compose
  * Run the TeaStore on a Kubernetes Cluster
* [Deploy the TeaStore in one or several Java Application Server(s)](#deploy-the-teastore-in-java-application-servers)
* [Setup and run the TeaStore Development Environment](#setup-and-run-the-teastore-development-environment)

Please note that some common issues that might occur after deployment and their solutions are listed on our [Troubleshooting](Troubleshooting) page.

Also, please consider [citing us](Home#cite-us) if you use the TeaStore in your work.

# Run TeaStore Containers using Docker

The recommended way of running the TeaStore is by using docker containers. All services are available as docker images on [hub.docker.com](https://hub.docker.com) for download. The TeaStore consists of seven images. Five for each service, one for the registry, and one optional image with a pre-configured database. An alternative option to deploying the separate images is the use of the [`descartesresearch/teastore-all`](https://hub.docker.com/r/descartesresearch/teastore-all) image. It is designed for users who just want to take a look a the TeaStore using one single deployment. For most other use-cases, we recommend using the separate images.

## 1. Run as a Single Container

You can run the TeaStore in a single container, requiring only an external database. Use this if you want to try and install the TeaStore as quickly as possible. For any advanced usage or research scenarios, run it [using a single container for each service](#2-run-as-multiple-single-service-containers). We also recommend against running the _teastore-all_ container together with other TeaStore containers, as configuring this is relatively tricky.

To set up the database, install it manually or run our TeaStore database container (recommended and easiest way):

`docker run -p 3306:3306 -d descartesresearch/teastore-db`

Next, start the *teastore-all* container and pass the address of the database as an environment variable. E.g., if the database runs on a host with the IP 10.1.1.1, start it as follows:

`docker run -e "DB_HOST=10.1.1.1" -p 8080:8080 -d descartesresearch/teastore-all`

Note: The _DB\_HOST_ environment variable **must not be "localhost" or "127.0.0.1"**. We recommend using the host machine's host name or externally accessible IP when running the database on the same machine as the TeaStore container.

You can access the TeaStore's UI on the published port. E.g., when running on a host with the IP 10.1.1.2, access using:

http://10.1.1.2:8080/tools.descartes.teastore.webui/

## 2. Run as Multiple Single Service Containers

Running the TeaStore as single use containers is the recommended way for benchmarking, testing and modelling. The store consists of the registry image, five service images and a pre-configured database image running MariaDB. All images to run the containers are shown below. All containers except `teastore-db` support different environment variables that can be set on container start. Instead of running each service with a seperate `docker run`, we also provide sample docker-compose files [in the next section](#3-run-the-teastore-using-docker-compose). Note that we provide additional information for users intending to run the TeaStore on Kubernetes [in section 4](#4-run-the-teastore-on-a-kubernetes-cluster).

* _REGISTRY\_HOST_ : The host name or IP of the machine running the registry container.
* _REGISTRY\_PORT_ : The port of the machine running the registry container.
* _HOST\_NAME_ : The host name or IP of the machine that will be running the container. Uses the OS-provided hostname if unset.
  * Alternatively: _USE\_POD\_IP_ : Use the Container's (or Pod's) IP as hostname when set to `true` and ignore the _HOST\_NAME_ variable. Use this instead of _HOST\_NAME_ [when deploying in Kubernetes](#3-run-the-teastore-on-a-kubernetes-cluster).
* _SERVICE\_PORT_ : The port of the machine that will be running the container and that is published via `-p`. The service will register at the registry using this port.
* _DB\_HOST_ : The host name or IP of the machine running the database (only needed for persistence service).
* _DB\_PORT_ : The port the database is bound to (only needed for persistence servcie).
* _PROXY\_NAME_ : Name of the front-end load balancer proxy (should only be needed for WebUI and only if it uses a front-end load balancer).
* _PROXY\_PORT_ : Port of the front-end load balancer proxy (should only be needed for WebUI and only if it uses a front-end load balancer).
* _RECOMMENDER\_RETRAIN\_LOOP\_TIME_ : Time in ms for the Recommender to wait before retraining itself. (Optional parameter for Recommender, set as 0 (disabled) by default).
* _RECOMMENDER\_ALGORITHM_ : Recommendation algorithm, valid values: "Popularity", "SlopeOne", "PreprocessedSlopeOne", "OrderBased". (Optional parameter for Recommender, set as "SlopeOne" by default).


All TeaStore docker images with their respective environment variables:

* [`descartesresearch/teastore-registry`](https://hub.docker.com/r/descartesresearch/teastore-registry)
	* Mandatory: SERVICE\_PORT
	* Recommended: HOST\_NAME
* [`descartesresearch/teastore-webui`](https://hub.docker.com/r/descartesresearch/teastore-webui)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT
	* Recommended: HOST\_NAME (or USE_POD_IP=true in Kubernetes)
	* Optional: PROXY\_NAME, PROXY\_PORT
* [`descartesresearch/teastore-auth`](https://hub.docker.com/r/descartesresearch/teastore-auth)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT
	* Recommended: HOST\_NAME (or USE_POD_IP=true in Kubernetes)
* [`descartesresearch/teastore-persistence`](https://hub.docker.com/r/descartesresearch/teastore-persistence)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT, DB\_HOST, DB\_PORT
	* Recommended: HOST\_NAME (or USE_POD_IP=true in Kubernetes)
* [`descartesresearch/teastore-recommender`](https://hub.docker.com/r/descartesresearch/teastore-recommender)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT
	* Recommended: HOST\_NAME (or USE_POD_IP=true in Kubernetes)
	* Optional: RECOMMENDER\_RETRAIN\_LOOP\_TIME, RECOMMENDER\_ALGORITHM
* [`descartesresearch/teastore-image`](https://hub.docker.com/r/descartesresearch/teastore-image)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT
	* Recommended: HOST\_NAME (or USE_POD_IP=true in Kubernetes)
* [`descartesresearch/teastore-db`](https://hub.docker.com/r/descartesresearch/teastore-db)
	* _none_

In case of a new installation, a working registry is the first container that must be active and the host name (or IP) as well as the used port must be known. The registry can be started with the following command. Remember to replace the example values with the correct values for your setup. The host name and port refer to the system running the docker service. Make sure that _SERVICE\_PORT_ and the port mapping to the docker container (`-p 10000:8080`) are identical.

`docker run -e "HOST_NAME=10.1.2.3" -e "SERVICE_PORT=10000" -p 10000:8080 -d descartesresearch/teastore-registry`

After the registry is up, start the database container needed for the persistence service. The image comes preconfigured and no configuration is necessary. This step can be skipped if you use your own MySQL or MariaDB. The host name or IP of your database server/container must be known to start the persistence service correctly.

`docker run -p 3306:3306 -d descartesresearch/teastore-db`

As the last step, all other services can be started with their respective `docker run` command. We recommend the following startup order and assume the registry is running on server 10.1.2.3 on port 10000, the other services running on 10.1.2.30 and the database at 10.1.2.20:3306. The values must be changed accordingly.

1. Persistence
	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=1111" -e "DB_HOST=10.1.2.20" -e "DB_PORT=3306" -p 1111:8080 -d descartesresearch/teastore-persistence`
2. Store
	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=2222" -p 2222:8080 -d descartesresearch/teastore-auth`
3. Recommender
 	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=3333" -p 3333:8080 -d descartesresearch/teastore-recommender`
4. Image Provider
 	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -p 4444:8080 -d descartesresearch/teastore-image`
5. WebUI
 	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=8080" -p 8080:8080 -d descartesresearch/teastore-webui`

Note that this example does not configure the _PROXY\_NAME_ and _PROXY\_PORT_ variables for the WebUI, as it assumes that no front-end load balancer is used. If one is used, both of these variables may be configured for the WebUI.

A new setup may have some common issues, due to JVM and OS configuration. Known issues are documented in the [Troubleshooting](Troubleshooting) page.

## 3. Run the TeaStore using Docker Compose
The multiple single container setup is suitable for to be used with Docker Compose as well.
One advantage of using docker-compose is the easy setup of internal networks. This allows the services to communicate with each other using hostnames defined as the service name in the docker-compose file.

We provide two sample docker-compose files:
 1. To deploy the TeaStore with Kieker monitoring enabled use:
`docker-compose -f docker-compose_kieker.yaml up -d`
 2. To deploy the TeaStore without Kieker use:
`docker-compose -f docker-compose_default.yaml up -d`

Both Variants by default expose the TeaStore WebUI on port `8080` allowing access to the WebUI under `localhost:8080/tools.descartes.teastore.webui/`.
See [Section Testing and Benchmarking](Testing-and-Benchmarking#3-instrumenting-the-teastore) for details regarding Kieker monitoring.

Of course, the same environment variables described in the [previous section](#2-run-as-multiple-single-service-containers) can be used in the docker-compose file as well.

To shutdown the containers that were started with docker-compose run:
`docker-compose -f DOCKER_COMPOSE_FILE down`

## 4. Run the TeaStore on a Kubernetes Cluster
The TeaStore Docker containers can be used in a Kubernetes Setup. In general, we see two ways of configuring TeaStore on Kubernetes:

  1. Configure Kubernetes to deploy the TeaStore pods, but have pods resolve each other and communicate directly using Ribbon (the client side load balancer provided inside each TeaStore service instance).
  2. Configure TeaStore to use Kubernetes _ClusterIP_ for addressing services. This way, all communication is routed through Kubernetes.

We see the following benefits and drawbacks of both methods: (1) Using Ribbon in Kubernetes emulates the communication and performance of a non-Kubernetes setup, enhancing comparability. Therefore, we recommend this option. (2) Using _ClusterIP_ enables use and instrumentation of internal Kubernetes load balancing, which is useful for tests and research focussing on these aspects. It is noteworthy that the second option "tricks" the TeaStore registry into thinking that only a single instance of each service is present. The TeaStore's service status report page will not provide correct results in this case.

We provide sample manifests to quickly deploy setups for both variants:

  1. To deploy TeaStore using the client side load Balancer Ribbon use:  
     `kubectl create -f https://raw.githubusercontent.com/DescartesResearch/TeaStore/master/examples/kubernetes/teastore-ribbon.yaml`
  2. To deploy TeaStore using the Kubernetes _ClusterIP_ feature use:  
     `kubectl create -f https://github.com/DescartesResearch/TeaStore/blob/master/examples/kubernetes/teastore-clusterip.yaml`

Both variants expose the TeaStore WebUI using _NodeIP_ on Port `30080`, you can access the UI using `http://K8S_NODE_IP:30080/tools.descartes.teastore.webui/`. You can change the way the TeaStore is exposed starting in line 188 in `teastore-ribbon.yaml` and line 241 in `teastore-clusterip.yaml`.
Note that both variants label all deployments, pods and services with the `app=teastore` label, making it easy to shutdown the entire teastore using `kubectl delete pods,deployments,services -l app=teastore`. Also note that our yamls do not define resource requests. You will have to add these if you want to enable utilization based autoscaling.

We also provide yamls to run an [instrumented variant of the TeaStore in Kubernetes](Testing-and-Benchmarking#3211-amqp-logging-in-kubernetes).

# Deploy the TeaStore in Java Application Server(s)

The TeaStore is built to Java WARs, which can be deployed on any Java application container with support for Java Servlet 3.1. It has been primarily tested on Tomcat 8.5, which is the recommended container to use. The TeaStore has six WARs, one for each of the five services and one for the registry.

Generally, different services may be co-located in the same application container or be distributed across multiple application server instances as desired. However, multiple instances of the same service must be distributed and can not run in the same application container. At least one instance of each service must be running at any time for the TeaStore to remain functional.

Download the latest release WARs [here](https://se3.informatik.uni-wuerzburg.de/teastore/release/):

* [Registry WAR](https://se3.informatik.uni-wuerzburg.de/teastore/release/latest/tools.descartes.teastore.registry/target/tools.descartes.teastore.registry.war)
* [WebUI Service WAR](https://se3.informatik.uni-wuerzburg.de/teastore/release/latest/tools.descartes.teastore.webui/target/tools.descartes.teastore.webui.war)
* [Image Provider Service WAR](https://se3.informatik.uni-wuerzburg.de/teastore/release/latest/tools.descartes.teastore.image/target/tools.descartes.teastore.image.war)
* [Authentication Service WAR](https://se3.informatik.uni-wuerzburg.de/teastore/release/latest/tools.descartes.teastore.auth/target/tools.descartes.teastore.auth.war)
* [Recommender Service WAR](https://se3.informatik.uni-wuerzburg.de/teastore/release/latest/tools.descartes.teastore.recommender/target/tools.descartes.teastore.recommender.war)
* [Persistence Provider Service WAR](https://se3.informatik.uni-wuerzburg.de/teastore/release/latest/tools.descartes.teastore.persistence/target/tools.descartes.teastore.persistence.war)

## 1. Running in a Single Application Server

To run the TeaStore in a single application server, simply deploy all the WARs on that server and start it. The services will always assume that the registry runs locally on port 8080, unless otherwise configured. If the port is not 8080, specify the Java environment variable as documented below for the multiple container setup.

The TeaStore requires a running and configured MySQL/MariaDB database as detailed below in [3. Database configuration](#3-database-configuration). Note that the application server must have a working MySQL/MariaDB driver installed, the driver is not provided with the services.

## 2. Running on Multiple Application Servers

When running the TeaStore on multiple servers, each server must be configured so that services can register with the registry. This is done by setting Java environment variables. In a Tomcat environment, this can be achieved using the _context.xml_. We also use the Java environment for configuring additional properties, such as database location. Specifically, we allow specification of the following environment variables:
* _servicePort_ : The port under which the services in this container are reachable.
* _hostName_ : The host name (or IP) under which the services in this container are reachable. Uses the OS-provided host name by default.
  * Note: You can also set the _useHostIP_ (type: String) property to `"true"`. This will cause the Service to ignore the _hostName_ and use whatever the OS reports as its IP instead. Use of this feature is only recommended for highly specialized setups (e.g., when using KUBERNETES).
* _registryURL_ : Url of the registry service's REST endpoint. Services in this container will use this URL to register.
* **OPTIONAL** _databaseHost_ : Hostname for the server running the MySQL/MariaDB database. Specify this if database is not running on localhost.
* **OPTIONAL** _databasePort_ : Port for the MySQL/MariaDB database. Specify this if database is not running on 3306.

Usually, we use the Tomcat's root _context.xml_ for specifying the environment variables, as they are the same for all services on this Tomcat. Below is an example _context.xml_ that configures a Tomcat that runs on port 8081 and runs on a server with IP 10.0.1.3. It registers its services on another container running on localhost at port 8080:

    <?xml version="1.0" encoding="UTF-8"?>
    <Context>
    
        <!-- Default configuration and other configuration values here.    -->

        <!-- Service registration settings, almost always required. -->
        <Environment name="servicePort" value="8081"
            type="java.lang.String" override="false"/>
        <Environment name="hostName" value="10.0.1.3"
            type="java.lang.String" override="false"/>
        <Environment name="registryURL" value="http://localhost:8080/tools.descartes.teastore.registry/rest/services/"
            type="java.lang.String" override="false"/>

        <!-- Database settings, specify if not localhost:3306 -->
        <Environment name="databaseHost" value="10.0.1.1"
            type="java.lang.String" override="false"/>
        <Environment name="databasePort" value="33003"
            type="java.lang.String" override="false"/>

        <!-- General Tomcat setting: disable session persistence; improves startup times. -->
        <Manager pathname="" />
    </Context>

Note that the TeaStore's registry is simple on purpose and does not require any special configuration. However, it is always recommended to start the application server with the registry first before any other services are started. Other application servers may be started and stopped (using an orderly shutdown) at any time during run-time, as long as at least one instance of each service remains active. The registry will also detect services failures when they miss sending their heartbeat. To check the service status, use the status page of any WebUI instance (http://IP:PORT/tools.descartes.teastore.webui/status).

## 3. Database configuration

The TeaStore's persistence services use a MySQL/MariaDB database. The database host and port must be configured in the Java environemnt of all containers running persistence services (unless it's localhost:3306, see the example _context.xml_ in [2. Running on Multiple Containers](#2-running-on-multiple-containers)). In addition, all containers running persistence services must have a MySQL/MariaDB driver installed. The TeaStore then expects the MySQL/MariaDB database to have a database named "_teadb_" that can be accessed with the user "_teauser_" using the password "_teapassword_". The store automatically creates the required tables and resets them using the web UI.

To summarize, Database settings:
* Default Host: **localhost**; can be changed in Java environment (_context.xml_)
* Default Port: **3306**; can be changed in Java environment (_context.xml_)
* Database name: **teadb**
* Database user: **teauser**; Must have all privileges on _teadb_
* Database password: **teapassword**

## 4. Viewing the WebUI in a Browser

The TeaStore does not have a front-end load balancer, as front-end load balancer testing is one of its use cases. However, you can access the store in any browser by pointing it to any WebUI service instance. Assuming that an application server with the webui is running on port 8080 on localhost, you would access the web UI using this address:
http://localhost:8080/tools.descartes.teastore.webui/

## 5. Common Issues with a New Setup

A new setup may have some common issues, due to JVM and OS configuration. Known issues are documented in the [Troubleshooting](Troubleshooting) page. These issues include [Tomcat starting slowly](Troubleshooting#tomcat-re-starts-extremely-slowly).

# Setup and Run the TeaStore Development Environment

The TeaStore is developed using the Eclipse IDE and built using Maven. Following, we describe how to setup an Eclipse development environment and Tomcat 8.5 Container for developing, running, and testing the TeaStore.

**Small warning**: When importing the projects into Eclipse and deploying them on the Tomcat, Eclipse tends to modify some of the setting files and break the projects. If that happens, replace all modified files with the HEAD, clean the projects and restart Eclipse (a lot).

## 1. Directory Structure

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

## 2. Setting up required Software

* Recommended IDE is Eclipse JavaEE Edition:
http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/oxygenr  
Download and install as usual.
    * Note: You MUST configure your Eclipse to use a __Java 8 JDK__ as default Java
      environment. A JRE will not work with Maven.
* Development also requires a Servlet Container / Application Server. We
recommend Tomcat 8.5. Eclipse must be configured to run with Tomcat (see below).

### 2.1 Setup Tomcat

* Download the latest Tomcat 8.5 from the tomcat website:
http://tomcat.apache.org/download-80.cgi
* Extract to a directory of your choice
* In Eclipse
    * Window -> Show View -> Servers
    * Right click in server view -> New -> Server
    * In the list select "Tomcat v8.5 Server", host name and Server name must
      remain at default values:  
    Server's host name: "localhost"  
    Server name: "Tomcat v8.5 Server at localhost"
    * click "Next"
    * Select your tomcat directory for "Tomcat installation directory", as JRE
      select "Workbench default JRE"
    * click "Next"
    * Skip adding any projects to the server for now.
    * "Finish"

### 2.2 Deploy Application on Tomcat in Eclipse

For this step, all applications must have been imported into the Eclipse
workspace.

All regular "Jar" (_interfaces_ and _utilities_) projects must
have been imported into Eclipse. Once that is achieved, we can add the
web-projects (_services_) to tomcat.

* Add the services to the server:
    * In the Servers View right click on the Tomcat server
      -> "Add and Remove..."
    * Select all avalable _tools.descartes.teastore projects_ and click
      "Add All >>"
    * Click "Finish"; You may have to "clean", "publish"
      and/or restart the server

### 2.3 Install CheckStyle ###

Install Checkstyle into your Eclipse. You can find it here (Browser Link):
http://eclipse-cs.sourceforge.net/

The TeaStore uses the well-established and SPEC RG approved
LIMBO-Checkstyle. It is located in the root directory of the TeaStore
Git repository. To add it to your Eclipse:

* Window -> Preferences -> Checkstyle
* New...
* As Type, select _External Configuration File_, enter a name of your choice,
  as the Location select the _limbo_checkstyle.xml_ in the teastore's Git root
* "Ok"
* Select the newly added checkstyle in the list and click "Set as Default"
* "Ok"

### 2.4 Access the WebUI from Eclipse ###

Start the tomcat, the WebUI should be at:
http://localhost:8080/tools.descartes.teastore.webui/

Alternatively: right click on the WebUI Project -> "Run as ..." -> Run on Server

## 3. Database in Development Environment

Per default, the TeaStore looks for a MySQL/MariaDB database on localhost at port 3306. When running in Eclipse, the Persistence service is configured to use a temporary in-memory HyperSQL database instead. This is done by setting the Java env variable `inMemoryDB` to `true`. The Persistence service ships with a `context.xml` file in `src/dev/webapp/META-INF` that sets this variable. It is included in Eclipse's deployment assembly to be automatically deployed on the development environment's Tomcat with along the persistence service, enabling the in-memory database.