You may want to test and benchmark using the Pet Supply Store for all kinds of purposes. This section thus provides a guide about some of the existing and recommended deployment, load generation, and instrumentation options that you may want to use when testing.

# 1. Deploying the Pet Supply Store for Testing

In general, the three deployment options described on the [Getting Started](Getting-Started) page apply. We offer three ways of deploying and running the Pet Supply Store:
* The easiest way: [Run Pet Supply Store Container(s) using Docker](Getting-Started#run-pet-supply-store-containers-using-docker) (Recommended)
* [Deploy the Pet Supply Store in one or several Java Application Container(s)](Getting-Started#deploy-the-pet-supply-store-in-java-application-containers)
* [Setup and run the Pet Supply Store Development Environment](Getting-Started#setup-and-run-the-pet-supply-store-development-environment)

We recommend using the Docker deployment, as it is the easiest. We also provide instrumented Containers (using [Kieker](http://kieker-monitoring.net)) that may be useful when requiring additional instrumentation. Manual deployment in application containers is primarily necessary, if you are using specialized or modified application containers for your tests. Setting up the development environment is only necessary if you intend to modify the code.

# 2. Generating Load

Generate load by sending HTTP Requests either to the WebUI service instances or to a self-configured front-end load balancer. You can send requests using your browser. For more controlled testing and for testing at higher loads, you may want to use a load generator. Any HTTP load generator, capable of sending POST and GET requests and supporting Cookies should work with the Pet Supply Store.

We recommend using one of our tested load generators:

1. [LIMBO HTTP Load Generator](#21-limbo-http-load-generator): High-performance load generator for dynamically varying loads. Scripts requests using LUA scripts and supports power measurements.
2. [JMeter](22-jmeter): Established web application testing tool with test definition UI and many available plug-ins.

## 2.1 LIMBO HTTP Load Generator

The [LIMBO HTTP Load Generator](https://github.com/joakimkistowski/HTTP-Load-Generator) (download the binary [here](https://se2.informatik.uni-wuerzburg.de/files/httploadgenerator.jar)) is a load generator designed to generate HTTP loads with varying load intensities. It uses load intensity specifications as specified by [LIMBO](http://descartes.tools/limbo) to generate loads that vary in intensity (number of requests per second) over time. The load generator logs application level data and supports connecting to external power measurement daemons. It specifies the HTTP requests themselves using LUA scripts, which are read at run-time. You can get an overview of the HTTP Load Generator by reading its [online documentation](https://github.com/joakimkistowski/HTTP-Load-Generator/blob/master/README.md).

The HTTP Load Generator must be deployed on two machines to run. It uses a load generator machine from which load is generated, requests are sent, and responses are received. As an additional machine, it must be deployed on a director machine (this is usually your PC) from which the test is controlled, where the config files are read, and where the result files are written.

To run the Pet Supply Store with the LIMBO HTTP Load Generator, you must do the following (assuming the Pet Supply Store is already up and running):

1. Deploy and start the load generator
2. Create/download a load intensity profile
3. Create/download a request definition script
4. Run the load generator

### 2.1.1 Deploying and starting the Load Generator

First choose a load generator machine. Deploy the HTTP Load Generator Jar (download [here](https://se2.informatik.uni-wuerzburg.de/files/httploadgenerator.jar)) on the load generator machine and start it in load generator mode with the _-l_ switch:

    $ java -jar httploadgenerator.jar -l

### 2.1.2 Create/Download a Load Intensity Profile

Next, download or create a load intensity profile for your test. You can download an [example load intensity profile here](https://github.com/joakimkistowski/HTTP-Load-Generator/tree/master/examplefiles/curveArrivalRates.csv). To create your own, we recommend using the [LIMBO tool](http://descartes.tools/limbo). You can also simply write your own CSV file. The format and use of LIMBO for load profile creation is explained [here](https://github.com/joakimkistowski/HTTP-Load-Generator#31-creating-a-custom-load-intensity-arrival-rate-profile).

Place your load intensity profile on the director machine. For simplicity, the following instructions will assume that you have placed it in the same directory as the _httploadgenerator.jar_.

### 2.1.3 Create/Download a Request Definition Script

The request definition script defines which requests to send. It can create context-sensitive requests based on the responses and is defined in the LUA scripting language. The library functions to be used in the script are documented [here](https://github.com/joakimkistowski/HTTP-Load-Generator#32-scripting-the-requests-themselves).

To start, download one of our Pet Supply Store request profiles and place it on the director machine. For simplicity, place it in the same directory as the _httploadgenerator.jar_.

We provide these two reqeust scripts:

* TODO
* TODO

## 2.2 JMeter

# 3. Instrumenting the Pet Supply Store
We provide two ways to monitor the PetSupplyStore. The store can be manually instrumented, alternatively we provide docker containers with [Kieker](http://kieker-monitoring.net/) instrumentation. 

# 3.1 Manual Instrumentation
To manualy instrument the PetSupplyStore with an APM tool follow the instructions to setup the PetSupplyStore in an [application container](https://github.com/DescartesResearch/Pet-Supply-Store/wiki/Getting-Started#deploy-the-pet-supply-store-in-java-application-containers) or use the docker containers from [here](https://github.com/DescartesResearch/Pet-Supply-Store/wiki/Getting-Started#run-pet-supply-store-containers-using-docker). From here on out the PetSupplyStore can be instrumented like any other application, for further instruction see the documentation for the APM tool.

# 3.2 Docker containers with Kieker
We provide docker containers for all services which are already instrumented using [Kieker](http://kieker-monitoring.net/). These containers can be found at:

* [`descartesresearch/petsupplystore-registry-kieker`](https://hub.docker.com/descartesresearch/petsupplystore-registry-kieker)
* [`descartesresearch/petsupplystore-webui-kieker`](https://hub.docker.com/descartesresearch/petsupplystore-webui-kieker)
* [`descartesresearch/petsupplystore-store-kieker`](https://hub.docker.com/descartesresearch/petsupplystore-store-kieker)
* [`descartesresearch/petsupplystore-persistence-kieker`](https://hub.docker.com/descartesresearch/petsupplystore-persistence-kieker)
* [`descartesresearch/petsupplystore-recommender-kieker`](https://hub.docker.com/descartesresearch/petsupplystore-recommender-kieker)
* [`descartesresearch/petsupplystore-image-kieker`](https://hub.docker.com/descartesresearch/petsupplystore-image-kieker)

In addition to the parameterization described [here](https://github.com/DescartesResearch/Pet-Supply-Store/wiki/Getting-Started#2-run-as-multiple-single-service-containers) a volume needs to be mounted to which the log files are written. This can be done by adding the following to the docker run command:
`-v AbsolutePathToLogFolderOnYourSystem:/opt/kieker/logs`
Replace `AbsolutePathToLogFolderOnYourSystem` with the absolute path to the directory on the machine running docker in which the logs should be saved. 