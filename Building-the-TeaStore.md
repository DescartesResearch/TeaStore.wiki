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