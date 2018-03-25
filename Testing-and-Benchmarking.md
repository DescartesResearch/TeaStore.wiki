You may want to test and benchmark using the Tea Store for all kinds of purposes. This section provides a guide about some of the existing and recommended deployment, load generation, and instrumentation options that you may want to use when testing.

# 1. Deploying the Tea Store for Testing

In general, the three deployment options described on the [Getting Started](Getting-Started) page apply. We offer three ways of deploying and running the Tea Store:
* The easiest way: [Run Tea Store Container(s) using Docker](Getting-Started#run-tea-store-containers-using-docker) (Recommended)
* [Deploy the Tea Store in one or You may want to test and benchmark using the Tea Store for all kinds of purposes. This section provides a guide about some of the existing and recommended deployment, load generation, and instrumentation options that you may want to use when testing.

# 1. Deploying the Tea Store for Testing

In general, the three deployment options described on the [Getting Started](Getting-Started) page apply. We offer three ways of deploying and running the Tea Store:
* The easiest way: [Run Tea Store Container(s) using Docker](Getting-Started#run-tea-store-containers-using-docker) (Recommended)
* [Deploy the Tea Store in one or several Java Application Container(s)](Getting-Started#deploy-the-tea-store-in-java-application-containers)
* [Setup and run the Tea Store Development Environment](Getting-Started#setup-and-run-the-tea-store-development-environment)

We recommend using the Docker deployment, as it is the easiest. We also provide instrumented Containers (using [Kieker](http://kieker-monitoring.net)) that may be useful when requiring additional instrumentation. Manual deployment in application servers is primarily necessary if you are using specialized or modified application servers for your tests. Setting up the development environment is only necessary if you intend to modify the code.

# 2. Generating Load

Generate load by sending HTTP requests either to the WebUI service instances or to a self-configured front-end load balancer. You can send requests using your browser. For more controlled testing and for testing at higher loads, you may want to use a load generator. Any HTTP load generator capable of sending POST and GET requests and supporting Cookies should work with the Tea Store.

We recommend using one of our tested load generators:

1. [LIMBO HTTP Load Generator](#21-limbo-http-load-generator): High-performance load generator for dynamically varying loads. Scripts requests using LUA scripts and supports power measurements.
2. [JMeter](#22-jmeter): Established web application testing tool with test definition UI and many available plug-ins.

## 2.1 LIMBO HTTP Load Generator

The [LIMBO HTTP Load Generator](https://github.com/joakimkistowski/HTTP-Load-Generator) (download the binary [here](https://se3.informatik.uni-wuerzburg.de/httploadgenerator/tools.descartes.dlim.httploadgenerator/target/httploadgenerator.jar)) is a load generator designed to generate HTTP loads with varying load intensities. It uses load intensity specifications as specified by [LIMBO](http://descartes.tools/limbo) to generate loads that vary in intensity (number of requests per second) over time. The load generator logs application level data and supports connecting to external power measurement daemons. It specifies the HTTP requests themselves using LUA scripts, which are read at run-time. You can get an overview of the HTTP Load Generator by reading its [online documentation](https://github.com/joakimkistowski/HTTP-Load-Generator/blob/master/README.md).

The HTTP Load Generator must be deployed on at least two machines to run. It uses at least one load generator machine from which load is generated, requests are sent, and responses are received. As an additional machine, it must be deployed on a director machine (this is usually your PC) from which the test is controlled. Config files are read from the director machine and result files are written to this machine as well.

To run the Tea Store with the LIMBO HTTP Load Generator, you must do the following (assuming the Tea Store is already up and running):

1. Deploy and start the load generator
2. Create/download a load intensity profile
3. Create/download a request definition script
4. Run the load generator

### 2.1.1 Deploying and starting the Load Generator

First choose a load generator machine. Deploy the HTTP Load Generator Jar (download [here](https://se3.informatik.uni-wuerzburg.de/httploadgenerator/tools.descartes.dlim.httploadgenerator/target/httploadgenerator.jar)) on the load generator machine and start it in load generator mode with the _-l_ switch:

    $ java -jar httploadgenerator.jar -l

### 2.1.2 Create/Download a Load Intensity Profile

Next, download or create a load intensity profile for your test. To create your own, we recommend using the [LIMBO tool](http://descartes.tools/limbo). You can also simply write your own CSV file. The format and use of LIMBO for load profile creation is documented [here](https://github.com/joakimkistowski/HTTP-Load-Generator#31-creating-a-custom-load-intensity-arrival-rate-profile).

We provide these example load intensity profiles:

* [Low intensity stress test profile](https://github.com/DescartesResearch/teastore/blob/master/examples/httploadgenerator/increasingLowIntensity.csv): A profile with a linearly increasing load intensity for 2 minutes. Intensity increases to up to 100 requests per second. Use this profile if you are getting started.
*  [Medium intensity stress test profile](https://github.com/DescartesResearch/teastore/blob/master/examples/httploadgenerator/increasingMedIntensity.csv): A profile with a linearly increasing load intensity for 2 minutes. Intensity increases to up to 1000 requests per second.
* [High intensity stress test profile](https://github.com/DescartesResearch/teastore/blob/master/examples/httploadgenerator/increasingHighIntensity.csv): A profile with a linearly increasing load intensity for 2 minutes. Intensity increases to up to 2000 requests per second.

Place your load intensity profile on the director machine. For simplicity, the following instructions will assume that you have placed it in the same directory as the _httploadgenerator.jar_.

### 2.1.3 Create/Download a Request Definition Script

The request definition script defines which requests to send. It can create context-sensitive requests based on the responses and is defined in the LUA scripting language. The library functions to be used in the script are documented [here](https://github.com/joakimkistowski/HTTP-Load-Generator#32-scripting-the-requests-themselves).

To start, download one of our Tea Store request profiles and place it on the director machine. For simplicity, place it in the same directory as the _httploadgenerator.jar_.

We provide these two request scripts:

* [Browse Profile](https://github.com/DescartesResearch/teastore/blob/master/examples/httploadgenerator/petsupply_browse.lua): A profile that emulates users browsing the store, adding items to their shopping carts and then discarding the carts. Users place no orders and the database remains unchanged. We also provide a [load balancing version of this profile](https://github.com/DescartesResearch/teastore/blob/master/examples/httploadgenerator/petsupply_browse_lb.lua). The load balancing version is capable of sending requests to multiple UI services in case you want to address multiple web UI instances, but do not plan on using a dedicated front-end load balancer.
* TODO: The purchase profile is still WIP.

### 2.1.3 Run the load generator

To run the load generator, place the request definition script, load intensity profile, and _httploadgenerator.jar_ on your director machine and start the _httploadgenerator.jar_ in load generation mode (using the _-l_ switch) on the load generator machine.

You can run the test from your director by starting the _httploadgenerator.jar_ in director mode (using the _-d_ switch). A typical start command looks like this:

    $ java -jar httploadgenerator.jar -d -s 10.1.1.1 -a ./MYLOADINTENSITYPROFILE.csv -l ./MYREQUESTPROFILE.lua -r 5 -o MYOUTPUTFILENAME.csv -t 256

The example uses the following command-line switches (feel free to use the _-h_ switch for help):

* _-d_ : starts the **d**irector mode (required).
* _-s_ : specifies the addres**s** of the load generator machine. Use comma separated addresses if you use multiple load generator machines (no whitespaces!).
* _-a_ : specifies the **a**rrival rate file (load intensity profile).
* _-l_ : specifies the **l**ua user profile script.
* _-r_ : specifies the **r**andom seed for the exponential distribution that scedules the requests (strongly recommended).
* _-o_ : specifies the name of the **o**utput result csv file.
* _-t_ : specifies the number of load generation **t**hreads.

## 2.2 JMeter

Using JMeter should be fairly straight forward. Some documentation will appear here shortly.

# 3. Instrumenting the Tea Store
We provide two ways to monitor the teastore. The store can be instrumented manually in code or using an APM tool of your choice. Alternatively, we provide docker containers with [Kieker](http://kieker-monitoring.net/) instrumentation. 

# 3.1 Manual Instrumentation
To manually instrument the teastore with an APM tool follow the instructions to setup the Tea Store in an [application container](https://github.com/DescartesResearch/teastore/wiki/Getting-Started#deploy-the-tea-store-in-java-application-containers) or use the docker containers from [here](https://github.com/DescartesResearch/teastore/wiki/Getting-Started#run-tea-store-containers-using-docker). Using such a deployment, the Tea Store can be instrumented just like any other application. For further instruction see the documentation of your APM tool.

# 3.2 Docker containers with Kieker
We provide docker containers for all services which are already instrumented using [Kieker](http://kieker-monitoring.net/). These containers can be found at:

* [`descartesresearch/teastore-registry-kieker`](https://hub.docker.com/descartesresearch/teastore-registry-kieker)
* [`descartesresearch/teastore-webui-kieker`](https://hub.docker.com/descartesresearch/teastore-webui-kieker)
* [`descartesresearch/teastore-auth-kieker`](https://hub.docker.com/descartesresearch/teastore-auth-kieker)
* [`descartesresearch/teastore-persistence-kieker`](https://hub.docker.com/descartesresearch/teastore-persistence-kieker)
* [`descartesresearch/teastore-recommender-kieker`](https://hub.docker.com/descartesresearch/teastore-recommender-kieker)
* [`descartesresearch/teastore-image-kieker`](https://hub.docker.com/descartesresearch/teastore-image-kieker)

In addition to the parameters required to launch non-instrumented containers, as described [here](https://github.com/DescartesResearch/teastore/wiki/Getting-Started#2-run-as-multiple-single-service-containers), the Kieker-instrumented versions of the services require mounting of a volume for log files. You can mount the volume using the following docker command-line switch:
`-v AbsolutePathToLogFolderOnYourSystem:/opt/kieker/logs`
`AbsolutePathToLogFolderOnYourSystem` must be an absolute path to a directory on the machine running docker. Logs will be written to this directory. 

As with the regular setup, the registry must be started first using the following command (remember to replace example values). The host name and port refer to the system running the docker service. Make sure that _SERVICE\_PORT_ and the port mapping to the docker container (`-p 10000:8080`) are identical. In this scenario the logs are saved to _/var/logs/registry_, change this path accordingly.

`docker run -v /var/logs/registry:/opt/kieker/logs -e "HOST_NAME=10.1.2.3" -e "SERVICE_PORT=10000" -p 10000:8080 -d descartesresearch/teastore-registry-kieker`

Next, start a database, just as you would if you were running the uninstrumented Tea Store:

`docker run -p 3306:3306 -d descartesresearch/teastore-db`

Finally, all other services can be started with their respective `docker run` command. We recommend the following startup order and assume the registry is running on server 10.1.2.3 on port 10000, the Tea Store services are running on 10.1.2.30 and the database at 10.1.2.20:3306. The values must be changed accordingly for your setup. 

1. Persistence
	`docker run -v /var/logs/persistence:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=1111" -e "DB_HOST=10.1.2.20" -e "DB_PORT=3306" -p 1111:8080 -d descartesresearch/teastore-persistence-kieker`
2. Authentication
	`docker run -v /var/logs/store:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=2222" -p 2222:8080 -d descartesresearch/teastore-auth-kieker`
3. Recommender
 	`docker run -v /var/logs/recommender:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=3333" -p 3333:8080 -d descartesresearch/teastore-recommender-kieker`
4. Image Provider
 	`docker run -v /var/logs/image:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -p 4444:8080 -d descartesresearch/teastore-image-kieker`
5. WebUI
 	`docker run -v /var/logs/webui:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=8080" -p 8080:8080 -d descartesresearch/teastore-webui-kieker`

To run analysis on the generated Kieker traces, copy all trace files into one parent folder and run the kieker trace analysis on the logs as described [here](http://eprints.uni-kiel.de/16537/67/kieker-1.12-userguide.pdf).

Also note that you can, of course, freely combine instrumented and un-instrumented services.several Java Application Container(s)](Getting-Started#deploy-the-tea-store-in-java-application-containers)
* [Setup and run the Tea Store Development Environment](Getting-Started#setup-and-run-the-tea-store-development-environment)

We recommend using the Docker deployment, as it is the easiest. We also provide instrumented Containers (using [Kieker](http://kieker-monitoring.net)) that may be useful when requiring additional instrumentation. Manual deployment in application servers is primarily necessary if you are using specialized or modified application servers for your tests. Setting up the development environment is only necessary if you intend to modify the code.

# 2. Generating Load

Generate load by sending HTTP requests either to the WebUI service instances or to a self-configured front-end load balancer. You can send requests using your browser. For more controlled testing and for testing at higher loads, you may want to use a load generator. Any HTTP load generator capable of sending POST and GET requests and supporting Cookies should work with the Tea Store.

We recommend using one of our tested load generators:

1. [LIMBO HTTP Load Generator](#21-limbo-http-load-generator): High-performance load generator for dynamically varying loads. Scripts requests using LUA scripts and supports power measurements.
2. [JMeter](#22-jmeter): Established web application testing tool with test definition UI and many available plug-ins.

## 2.1 LIMBO HTTP Load Generator

The [LIMBO HTTP Load Generator](https://github.com/joakimkistowski/HTTP-Load-Generator) (download the binary [here](https://se3.informatik.uni-wuerzburg.de/httploadgenerator/tools.descartes.dlim.httploadgenerator/target/httploadgenerator.jar)) is a load generator designed to generate HTTP loads with varying load intensities. It uses load intensity specifications as specified by [LIMBO](http://descartes.tools/limbo) to generate loads that vary in intensity (number of requests per second) over time. The load generator logs application level data and supports connecting to external power measurement daemons. It specifies the HTTP requests themselves using LUA scripts, which are read at run-time. You can get an overview of the HTTP Load Generator by reading its [online documentation](https://github.com/joakimkistowski/HTTP-Load-Generator/blob/master/README.md).

The HTTP Load Generator must be deployed on at least two machines to run. It uses at least one load generator machine from which load is generated, requests are sent, and responses are received. As an additional machine, it must be deployed on a director machine (this is usually your PC) from which the test is controlled. Config files are read from the director machine and result files are written to this machine as well.

To run the Tea Store with the LIMBO HTTP Load Generator, you must do the following (assuming the Tea Store is already up and running):

1. Deploy and start the load generator
2. Create/download a load intensity profile
3. Create/download a request definition script
4. Run the load generator

### 2.1.1 Deploying and starting the Load Generator

First choose a load generator machine. Deploy the HTTP Load Generator Jar (download [here](https://se3.informatik.uni-wuerzburg.de/httploadgenerator/tools.descartes.dlim.httploadgenerator/target/httploadgenerator.jar)) on the load generator machine and start it in load generator mode with the _-l_ switch:

    $ java -jar httploadgenerator.jar -l

### 2.1.2 Create/Download a Load Intensity Profile

Next, download or create a load intensity profile for your test. To create your own, we recommend using the [LIMBO tool](http://descartes.tools/limbo). You can also simply write your own CSV file. The format and use of LIMBO for load profile creation is documented [here](https://github.com/joakimkistowski/HTTP-Load-Generator#31-creating-a-custom-load-intensity-arrival-rate-profile).

We provide these example load intensity profiles:

* [Low intensity stress test profile](https://github.com/DescartesResearch/tea-store/blob/master/examples/httploadgenerator/increasingLowIntensity.csv): A profile with a linearly increasing load intensity for 2 minutes. Intensity increases to up to 100 requests per second. Use this profile if you are getting started.
*  [Medium intensity stress test profile](https://github.com/DescartesResearch/tea-store/blob/master/examples/httploadgenerator/increasingMedIntensity.csv): A profile with a linearly increasing load intensity for 2 minutes. Intensity increases to up to 1000 requests per second.
* [High intensity stress test profile](https://github.com/DescartesResearch/tea-store/blob/master/examples/httploadgenerator/increasingHighIntensity.csv): A profile with a linearly increasing load intensity for 2 minutes. Intensity increases to up to 2000 requests per second.

Place your load intensity profile on the director machine. For simplicity, the following instructions will assume that you have placed it in the same directory as the _httploadgenerator.jar_.

### 2.1.3 Create/Download a Request Definition Script

The request definition script defines which requests to send. It can create context-sensitive requests based on the responses and is defined in the LUA scripting language. The library functions to be used in the script are documented [here](https://github.com/joakimkistowski/HTTP-Load-Generator#32-scripting-the-requests-themselves).

To start, download one of our Tea Store request profiles and place it on the director machine. For simplicity, place it in the same directory as the _httploadgenerator.jar_.

We provide these two request scripts:

* [Browse Profile](https://github.com/DescartesResearch/tea-store/blob/master/examples/httploadgenerator/petsupply_browse.lua): A profile that emulates users browsing the store, adding items to their shopping carts and then discarding the carts. Users place no orders and the database remains unchanged. We also provide a [load balancing version of this profile](https://github.com/DescartesResearch/tea-store/blob/master/examples/httploadgenerator/petsupply_browse_lb.lua). The load balancing version is capable of sending requests to multiple UI services in case you want to address multiple web UI instances, but do not plan on using a dedicated front-end load balancer.
* TODO: The purchase profile is still WIP.

### 2.1.3 Run the load generator

To run the load generator, place the request definition script, load intensity profile, and _httploadgenerator.jar_ on your director machine and start the _httploadgenerator.jar_ in load generation mode (using the _-l_ switch) on the load generator machine.

You can run the test from your director by starting the _httploadgenerator.jar_ in director mode (using the _-d_ switch). A typical start command looks like this:

    $ java -jar httploadgenerator.jar -d -s 10.1.1.1 -a ./MYLOADINTENSITYPROFILE.csv -l ./MYREQUESTPROFILE.lua -r 5 -o MYOUTPUTFILENAME.csv -t 256

The example uses the following command-line switches (feel free to use the _-h_ switch for help):

* _-d_ : starts the **d**irector mode (required).
* _-s_ : specifies the addres**s** of the load generator machine. Use comma separated addresses if you use multiple load generator machines (no whitespaces!).
* _-a_ : specifies the **a**rrival rate file (load intensity profile).
* _-l_ : specifies the **l**ua user profile script.
* _-r_ : specifies the **r**andom seed for the exponential distribution that scedules the requests (strongly recommended).
* _-o_ : specifies the name of the **o**utput result csv file.
* _-t_ : specifies the number of load generation **t**hreads.

## 2.2 JMeter

Using JMeter should be fairly straight forward. Some documentation will appear here shortly.

# 3. Instrumenting the Tea Store
We provide two ways to monitor the teastore. The store can be instrumented manually in code or using an APM tool of your choice. Alternatively, we provide docker containers with [Kieker](http://kieker-monitoring.net/) instrumentation. 

# 3.1 Manual Instrumentation
To manually instrument the teastore with an APM tool follow the instructions to setup the teastore in an [application container](https://github.com/DescartesResearch/tea-store/wiki/Getting-Started#deploy-the-tea-store-in-java-application-containers) or use the docker containers from [here](https://github.com/DescartesResearch/tea-store/wiki/Getting-Started#run-tea-store-containers-using-docker). Using such a deployment, the teastore can be instrumented just like any other application. For further instruction see the documentation of your APM tool.

# 3.2 Docker containers with Kieker
We provide docker containers for all services which are already instrumented using [Kieker](http://kieker-monitoring.net/). These containers can be found at:

* [`descartesresearch/teastore-registry-kieker`](https://hub.docker.com/descartesresearch/teastore-registry-kieker)
* [`descartesresearch/teastore-webui-kieker`](https://hub.docker.com/descartesresearch/teastore-webui-kieker)
* [`descartesresearch/teastore-store-kieker`](https://hub.docker.com/descartesresearch/teastore-store-kieker)
* [`descartesresearch/teastore-persistence-kieker`](https://hub.docker.com/descartesresearch/teastore-persistence-kieker)
* [`descartesresearch/teastore-recommender-kieker`](https://hub.docker.com/descartesresearch/teastore-recommender-kieker)
* [`descartesresearch/teastore-image-kieker`](https://hub.docker.com/descartesresearch/teastore-image-kieker)

In addition to the parameters required to launch non-instrumented containers, as described [here](https://github.com/DescartesResearch/tea-store/wiki/Getting-Started#2-run-as-multiple-single-service-containers), the Kieker-instrumented versions of the services require mounting of a volume for log files. You can mount the volume using the following docker command-line switch:
`-v AbsolutePathToLogFolderOnYourSystem:/opt/kieker/logs`
`AbsolutePathToLogFolderOnYourSystem` must be an absolute path to a directory on the machine running docker. Logs will be written to this directory. 

As with the regular setup, the registry must be started first using the following command (remember to replace example values). The host name and port refer to the system running the docker service. Make sure that _SERVICE\_PORT_ and the port mapping to the docker container (`-p 10000:8080`) are identical. In this scenario the logs are saved to _/var/logs/registry_, change this path accordingly.

`docker run -v /var/logs/registry:/opt/kieker/logs -e "HOST_NAME=10.1.2.3" -e "SERVICE_PORT=10000" -p 10000:8080 -d descartesresearch/teastore-registry-kieker`

Next, start a database, just as you would if you were running the uninstrumented Tea Store:

`docker run -p 3306:3306 -d descartesresearch/teastore-db`

Finally, all other services can be started with their respective `docker run` command. We recommend the following startup order and assume the registry is running on server 10.1.2.3 on port 10000, the Tea Store services are running on 10.1.2.30 and the database at 10.1.2.20:3306. The values must be changed accordingly for your setup. 

1. Persistence
	`docker run -v /var/logs/persistence:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=1111" -e "DB_HOST=10.1.2.20" -e "DB_PORT=3306" -p 1111:8080 -d descartesresearch/teastore-persistence-kieker`
2. Store
	`docker run -v /var/logs/store:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=2222" -p 2222:8080 -d descartesresearch/teastore-store-kieker`
3. Recommender
 	`docker run -v /var/logs/recommender:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=3333" -p 3333:8080 -d descartesresearch/teastore-recommender-kieker`
4. Image Provider
 	`docker run -v /var/logs/image:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -p 4444:8080 -d descartesresearch/teastore-image-kieker`
5. WebUI
 	`docker run -v /var/logs/webui:/opt/kieker/logs -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=8080" -p 8080:8080 -d descartesresearch/teastore-webui-kieker`

To run analysis on the generated Kieker traces, copy all trace files into one parent folder and run the kieker trace analysis on the logs as described [here](http://eprints.uni-kiel.de/16537/67/kieker-1.12-userguide.pdf).

Also note that you can, of course, freely combine instrumented and un-instrumented services.