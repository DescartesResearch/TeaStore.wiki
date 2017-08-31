To get started, we recommend running the Pet Supply Store in an environment of your choice. We offer three ways of deploying and running the Pet Supply Store:

* Run Pet Supply Store Container(s) using Docker (Recommended)
* Deploy the Pet Supply Store in one or several Java Application Container(s)
* Setup and run the Pet Supply Store Development Environment

# Run Pet Supply Store Containers using Docker

TODO

# Deploy the Pet Supply Store in Java Application Container(s)

The Pet Supply Store is built to Java WARs, which can be deployed on any Java application container with support for Java Servlet 3.1. It has been primarily tested on Tomcat 8.5, which is the recommended container to use. The Pet Supply Store has six WARs, one for each of the five services and one for the registry.

Generally, different services may be co-located in the same application container or be distributed across multiple application server instances as desired. However, multiple instances of the same service must be distributed and can not run in the same application container. At least one instance of each service must be running at any time for the Pet Supply Store to remain functional.

## 1. Running in a Single Container

To run the Pet Supply Store in a single container, simply deploy all the WARs on that container and start it. The services will always assume that the registry runs locally on port 8080, unless otherwise configured. If the port is not 8080, specify the Java environment variable as documented below for the multiple container setup.

The Pet supply store requires a running and configured MySQL/MariaDB database ase detailed below in [3. Database configuration](#3-database-configuration). Note that the container must have a working MySQL/MariaDB driver installed, the driver is not provided with the services.

## 2. Running on Multiple Containers

When running the Pet Supply Store on multiple containers, each container must be configured so that services can register with the registry. This is done by setting Java environment variables. In a Tomcat environment, this can be achieved using the _context.xml_. We also use the Java environment for configuring additional properties, such as database location. Specifically, we allow specification of the following environment variables:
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
        <Environment name="hostName" value="10.0.1.4"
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

Note that the Pet Supply Store's registry is simple on purpose and does not require any special configuration. However, it is always recommended to start the container with the registry first before any other services are started. Other containers may be started and stopped (using an orderly shutdown) at any time during run-time, as long as at least one instance of each service remains active. The registry will also detect services failures when they miss sending their heartbeat. To check the service status, use the status page of any WebUI instance (http://IP:PORT/tools.descartes.petsupplystore.webui/status).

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

## 5. Improving Startup Times

Tomcat may start extremely slowly. To improve startup times, set the security provider to urandom. Specifically, edit the _java.security_ file of your JRE (eg. in _/etc/java-8-oracle/security/java.security_) find the line:

    securerandom.source=file:/dev/random

and change it to

    securerandom.source=file:/dev/urandom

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
