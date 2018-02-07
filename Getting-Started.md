To get started, we recommend running the Pet Supply Store in an environment of your choice. We offer three ways of deploying and running the Pet Supply Store:

* Run Pet Supply Store Container(s) using Docker (Recommended)
* Deploy the Pet Supply Store in one or several Java Application Server(s)
* Setup and run the Pet Supply Store Development Environment

Please note that some common issues that might occur after deployment and their solutions are listed on our [Troubleshooting](Troubleshooting) page.

# Run Pet Supply Store Containers using Docker

The recommended way of running the Pet Supply Store is by using docker containers. All services are available as docker images on [hub.docker.com](https://hub.docker.com) for download. The Pet Supply Store consists of seven images. Five for each service, one for the registry, and one optional image with a pre-configured database. An alternative option to deploying the separate images is the use of the [`descartesresearch/petsupplystore-all`](https://hub.docker.com/r/descartesresearch/petsupplystore-all) image. It is designed for users who just want to take a look a the Pet Supply Store using one single deployment. For most other use-cases, we recommend using the separate images.

## 1. Run as a Single Container

## 2. Run as Multiple Single Service Containers

Running the Pet Supply Store as single use containers is the recommended way for benchmarking, testing and modelling. The store consists of the registry image, five service images and a pre-configured database image running MariaDB. All images to run the containers are shown below. All containers except `petsupplystore-db` support different environment variables that can be set on container start. 

* _REGISTRY\_HOST_ : The host name or IP of the machine running the registry container.
* _REGISTRY\_PORT_ : The port of the machine running the registry container.
* _HOST\_NAME_ : The host name or IP of the machine that will be running the container. Uses the OS-provided hostname if unset.
* _SERVICE\_PORT_ : The port of the machine that will be running the container and that is published via `-p`. The service will register at the registry using this port.
* _DB\_HOST_ : The host name or IP of the machine running the database (only needed for persistence service).
* _DB\_PORT_ : The port the database is bound to (only needed for persistence servcie).
* _PROXY\_NAME_ : Name of the front-end load balancer proxy (should only be needed for WebUI and only if it uses a front-end load balancer).
* _PROXY\_PORT_ : Port of the front-end load balancer proxy (should only be needed for WebUI and only if it uses a front-end load balancer).
* _RECOMMENDER\_RETRAIN\_LOOP\_TIME_ : Time in ms for the Recommender to wait before retraining itself. (Optional parameter for Recommender, set as 0 (disabled) by default).
* _RECOMMENDER\_ALGORITHM_ : Recommendation algorithm, valid values: "Popularity", "SlopeOne", "PreprocessedSlopeOne", "OrderBased". (Optional parameter for Recommender, set as "SlopeOne" by default).


All Pet Supply Store docker images with their respective environment variables:

* [`descartesresearch/petsupplystore-registry`](https://hub.docker.com/r/descartesresearch/petsupplystore-registry)
	* Mandatory: SERVICE\_PORT
	* Recommended: HOST\_NAME
* [`descartesresearch/petsupplystore-webui`](https://hub.docker.com/r/descartesresearch/petsupplystore-webui)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT
	* Recommended: HOST\_NAME
	* Optional: PROXY\_NAME, PROXY\_PORT
* [`descartesresearch/petsupplystore-store`](https://hub.docker.com/r/descartesresearch/petsupplystore-store)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT
	* Recommended: HOST\_NAME
* [`descartesresearch/petsupplystore-persistence`](https://hub.docker.com/r/descartesresearch/petsupplystore-persistence)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT, DB\_HOST, DB\_PORT
	* Recommended: HOST\_NAME
* [`descartesresearch/petsupplystore-recommender`](https://hub.docker.com/r/descartesresearch/petsupplystore-recommender)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT
	* Recommended: HOST\_NAME
	* Optional: RECOMMENDER\_RETRAIN\_LOOP\_TIME, RECOMMENDER\_ALGORITHM
* [`descartesresearch/petsupplystore-image`](https://hub.docker.com/r/descartesresearch/petsupplystore-image)
	* Mandatory: REGISTRY\_HOST, REGISTRY\_PORT, SERVICE\_PORT
	* Recommended: HOST\_NAME
* [`descartesresearch/petsupplystore-db`](https://hub.docker.com/r/descartesresearch/petsupplystore-db)
	* _none_

In case of a new installation, a working registry is the first container that must be active and the host name (or IP) as well as the used port must be known. The registry can be started with the following command. Remember to replace the example values with the correct values for your setup. The host name and port refer to the system running the docker service. Make sure that _SERVICE\_PORT_ and the port mapping to the docker container (`-p 10000:8080`) are identical.

`docker run -e "HOST_NAME=10.1.2.3" -e "SERVICE_PORT=10000" -p 10000:8080 -d descartesresearch/petsupplystore-registry`

After the registry is up, start the database container needed for the persistence service. The image comes preconfigured and no configuration is necessary. This step can be skipped if you use your own MySQL or MariaDB. The host name or IP of your database server/container must be known to start the persistence service correctly.

`docker run -p 3306:3306 -d descartesresearch/petsupplystore-db`

As the last step, all other services can be started with their respective `docker run` command. We recommend the following startup order and assume the registry is running on server 10.1.2.3 on port 10000, the other services running on 10.1.2.30 and the database at 10.1.2.20:3306. The values must be changed accordingly.

1. Persistence
	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=1111" -e "DB_HOST=10.1.2.20" -e "DB_PORT=3306" -p 1111:8080 -d descartesresearch/petsupplystore-persistence`
2. Store
	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=2222" -p 2222:8080 -d descartesresearch/petsupplystore-store`
3. Recommender
 	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=3333" -p 3333:8080 -d descartesresearch/petsupplystore-recommender`
4. Image Provider
 	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -p 4444:8080 -d descartesresearch/petsupplystore-image`
5. WebUI
 	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=8080" -p 8080:8080 -d descartesresearch/petsupplystore-webui`

Note that this example does not configure the _PROXY\_NAME_ and _PROXY\_PORT_ variables for the WebUI, as it assumes that no front-end load balancer is used. If one is used, both of these variables must be configured for the WebUI.

A new setup may have some common issues, due to JVM and OS configuration. Known issues are documented in the [Troubleshooting](Troubleshooting) page. Specifically, the Pet Supply Store may [fail after a certain time](Troubleshooting#pet-supply-store-starts-failing-after-a-certain-time) before recovering again (usually after 1 minute).

# Deploy the Pet Supply Store in Java Application Server(s)

The Pet Supply Store is built to Java WARs, which can be deployed on any Java application container with support for Java Servlet 3.1. It has been primarily tested on Tomcat 8.5, which is the recommended container to use. The Pet Supply Store has six WARs, one for each of the five services and one for the registry.

Generally, different services may be co-located in the same application container or be distributed across multiple application server instances as desired. However, multiple instances of the same service must be distributed and can not run in the same application container. At least one instance of each service must be running at any time for the Pet Supply Store to remain functional.

Download the latest release WARs [here](https://se3.informatik.uni-wuerzburg.de/petsupplystore/release/):

* [Registry WAR](https://se3.informatik.uni-wuerzburg.de/petsupplystore/release/latest/tools.descartes.petsupplystore.registry/target/tools.descartes.petsupplystore.registry.war)
* [WebUI Service WAR](https://se3.informatik.uni-wuerzburg.de/petsupplystore/release/latest/tools.descartes.petsupplystore.webui/target/tools.descartes.petsupplystore.webui.war)
* [Image Provider Service WAR](https://se3.informatik.uni-wuerzburg.de/petsupplystore/release/latest/tools.descartes.petsupplystore.image/target/tools.descartes.petsupplystore.image.war)
* [Store Service WAR](https://se3.informatik.uni-wuerzburg.de/petsupplystore/release/latest/tools.descartes.petsupplystore.store/target/tools.descartes.petsupplystore.store.war)
* [Recommender Service WAR](https://se3.informatik.uni-wuerzburg.de/petsupplystore/release/latest/tools.descartes.petsupplystore.recommender/target/tools.descartes.petsupplystore.recommender.war)
* [Persistence Provider Service WAR](https://se3.informatik.uni-wuerzburg.de/petsupplystore/release/latest/tools.descartes.petsupplystore.persistence/target/tools.descartes.petsupplystore.persistence.war)

## 1. Running in a Single Application Server

To run the Pet Supply Store in a single application server, simply deploy all the WARs on that server and start it. The services will always assume that the registry runs locally on port 8080, unless otherwise configured. If the port is not 8080, specify the Java environment variable as documented below for the multiple container setup.

The Pet supply store requires a running and configured MySQL/MariaDB database ase detailed below in [3. Database configuration](#3-database-configuration). Note that the application server must have a working MySQL/MariaDB driver installed, the driver is not provided with the services.

## 2. Running on Multiple Application Servers

When running the Pet Supply Store on multiple servers, each server must be configured so that services can register with the registry. This is done by setting Java environment variables. In a Tomcat environment, this can be achieved using the _context.xml_. We also use the Java environment for configuring additional properties, such as database location. Specifically, we allow specification of the following environment variables:
* _servicePort_ : The port under which the services in this container are reachable.
* _hostName_ : The host name (or IP) under which the services in this container are reachable. Uses the OS-provided host name by default.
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
        <Environment name="registryURL" value="http://localhost:8080/tools.descartes.petsupplystore.registry/rest/services/"
            type="java.lang.String" override="false"/>

        <!-- Database settings, specify if not localhost:3306 -->
        <Environment name="databaseHost" value="10.0.1.1"
            type="java.lang.String" override="false"/>
        <Environment name="databasePort" value="33003"
            type="java.lang.String" override="false"/>

        <!-- General Tomcat setting: disable session persistence; improves startup times. -->
        <Manager pathname="" />
    </Context>

Note that the Pet Supply Store's registry is simple on purpose and does not require any special configuration. However, it is always recommended to start the application server with the registry first before any other services are started. Other application servers may be started and stopped (using an orderly shutdown) at any time during run-time, as long as at least one instance of each service remains active. The registry will also detect services failures when they miss sending their heartbeat. To check the service status, use the status page of any WebUI instance (http://IP:PORT/tools.descartes.petsupplystore.webui/status).

## 3. Database configuration

The Pet Supply Store's persistence services use a MySQL/MariaDB database. The database host and port must be configured in the Java environemnt of all containers running persistence services (unless it's localhost:3306, see the example _context.xml_ in [2. Running on Multiple Containers](#2-running-on-multiple-containers)). In addition, all containers running persistence services must have a MySQL/MariaDB driver installed. The Pet Supply Store then expects the MySQL/MariaDB database to have a database named "_petsupplydb_" that can be accessed with the user "_petsupplyuser_" using the password "_petsupplypassword_". The store automatically creates the required tables and resets them using the web UI.

To summarize, Database settings:
* Default Host: **localhost**; can be changed in Java environment (_context.xml_)
* Default Port: **3306**; can be changed in Java environment (_context.xml_)
* Database name: **petsupplydb**
* Database user: **petsupplyuser**; Must have all privileges on _petsupplydb_
* Database password: **petsupplypassword**

## 4. Viewing the WebUI in a Browser

The Pet Supply Store does not have a front-end load balancer, as front-end load balancer testing is one of its use cases. However, you can access the store in any browser by pointing it to any WebUI service instance. Assuming that an application server with the webui is running on port 8080 on localhost, you would access the web UI using this address:
http://localhost:8080/tools.descartes.petsupplystore.webui/

## 5. Common Issues with a New Setup

A new setup may have some common issues, due to JVM and OS configuration. Known issues are documented in the [Troubleshooting](Troubleshooting) page. These issues include [Tomcat starting slowly](Troubleshooting#tomcat-re-starts-extremely-slowly) and the Pet Supply Store [failing after a certain time](Troubleshooting#pet-supply-store-starts-failing-after-a-certain-time) before recovering again (usually after 1 minute).

# Setup and Run the Pet Supply Store Development Environment

The Pet Supply Store is developed using the Eclipse IDE and built using Maven. Following, we describe how to setup an Eclipse development environment and Tomcat 8.5 Container for developing, running, and testing the Pet Supply Store.

**Small warning**: When importing the projects into Eclipse and deploying them on the Tomcat, Eclipse tends to modify some of the setting files and break the projects. If that happens, replace all modified files with the HEAD, clean the projects and restart Eclipse (a lot).

## 1. Directory Structure

We structure all projects in the following categories
(and corresponding directories):

* _services_: all services build to WARs, they are deployed on an application
  server (Tomcat 8.5 in the dev environment)
    * _tools.descartes.petsupplystore.webui_: WebUI Component
    * _tools.descartes.petsupplystore.store_: Buisiness Logic Component
    * _tools.descartes.petsupplystore.recommender_: Recommender Component
    * _tools.descartes.petsupplystore.persistence_: Persistence Provider Component
    * _tools.descartes.petsupplystore.image_: Image Provider Component
    * _tools.descartes.petsupplystore.registry_: Registry
* _interfaces_: build to Jars, services depend on them
    * _tools.descartes.petsupplystore.entities_: Entities that are passed between
      services
* _utilities_: build to Jars, services depend on them
    * _tools.descartes.petsupplystore.registryclient_: Common client logic for
      communicating with the registry, as well as the client side load balancer
    * _tools.descartes.petsupplystore.rest_: Default REST endpoints and clients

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
Direct Links (Juli 2017):
    * Windows: http://mirror.synyx.de/apache/tomcat/tomcat-8/v8.5.16/bin/apache-tomcat-8.5.16-windows-x64.zip
    * Linux (don't apt-get!): http://mirror.synyx.de/apache/tomcat/tomcat-8/v8.5.16/bin/apache-tomcat-8.5.16.tar.gz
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
    * Select all avalable _tools.descartes.petsupplystore projects_ and click
      "Add All >>"
    * Click "Finish"; You may have to "clean", "publish"
      and/or restart the server

### 2.3 Install CheckStyle ###

Install Checkstyle into your Eclipse. You can find it here (Browser Link):
http://eclipse-cs.sourceforge.net/

The Pet Supply Store uses the well-established and SPEC RG approved
LIMBO-Checkstyle. It is located in the root directory of the Pett Suply Store
Git repository. To add it to your Eclipse:

* Window -> Preferences -> Checkstyle
* New...
* As Type, select _External Configuration File_, enter a name of your choice,
  as the Location select the _limbo_checkstyle.xml_ in the petstore's Git root
* "Ok"
* Select the newly added checkstyle in the list and click "Set as Default"
* "Ok"

### 2.4 Access the WebUI from Eclipse ###

Start the tomcat, the WebUI should be at:
http://localhost:8080/tools.descartes.petsupplystore.webui/

Alternatively: right click on the WebUI Project -> "Run as ..." -> Run on Server

## 3. Database in Development Environment

When running in Eclipse, the persistence service is configured to use an in-memory HyperSQL database. It does so by deploying the persistence.xml from the testing resource directory in addition to an hsql jar shipped specifically for running in Eclipse. For the user/developer, no database configuration is required.

Eclipse may show errors in the persistence pom.xml. If it does, apply the quick fix to ignore this error in the Eclipse preferences.

