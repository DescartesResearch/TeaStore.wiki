You may want to test and benchmark using the TeaStore for all kinds of purposes. This section provides a guide about some of the existing and recommended deployment, load generation, and instrumentation options that you may want to use when testing.

# 1. Deploying the TeaStore for Testing

In general, the three deployment options described on the [Getting Started](Getting-Started) page apply. We offer three ways of deploying and running the TeaStore:
* The easiest way: [Run TeaStore Container(s) using Docker](Getting-Started#run-teastore-containers-using-docker) (Recommended)
* [Deploy the TeaStore in one or several Java Application Container(s)](Getting-Started#deploy-the-teastore-in-java-application-containers)
* [Setup and run the TeaStore Development Environment](Getting-Started#setup-and-run-the-teastore-development-environment)

We recommend using the Docker deployment, as it is the easiest. We also provide instrumented Containers (using [Kieker](http://kieker-monitoring.net)) that may be useful when requiring additional instrumentation. Manual deployment in application servers is primarily necessary if you are using specialized or modified application servers for your tests. Setting up the development environment is only necessary if you intend to modify the code.

# 2. Generating Load

Generate load by sending HTTP requests either to the WebUI service instances or to a self-configured front-end load balancer. You can send requests using your browser. For more controlled testing and for testing at higher loads, you may want to use a load generator. Any HTTP load generator capable of sending POST and GET requests and supporting Cookies should work with the Tea Store.

We recommend using one of our tested load generators:

1. [LIMBO HTTP Load Generator](#21-limbo-http-load-generator): High-performance load generator for dynamically varying loads. Scripts requests using LUA scripts and supports power measurements.
2. [JMeter™](#22-jmeter): Established web application testing tool with test definition UI and many available plug-ins.

## 2.1 LIMBO HTTP Load Generator

The [LIMBO HTTP Load Generator](https://github.com/joakimkistowski/HTTP-Load-Generator) (download the binary [here](https://se3.informatik.uni-wuerzburg.de/httploadgenerator/tools.descartes.dlim.httploadgenerator/target/httploadgenerator.jar)) is a load generator designed to generate HTTP loads with varying load intensities. It uses load intensity specifications as specified by [LIMBO](http://descartes.tools/limbo) to generate loads that vary in intensity (number of requests per second) over time. The load generator logs application level data and supports connecting to external power measurement daemons. It specifies the HTTP requests themselves using LUA scripts, which are read at run-time. You can get an overview of the HTTP Load Generator by reading its [online documentation](https://github.com/joakimkistowski/HTTP-Load-Generator/blob/master/README.md).

The HTTP Load Generator must be deployed on at least two machines to run. It uses at least one load generator machine from which load is generated, requests are sent, and responses are received. As an additional machine, it must be deployed on a director machine (this is usually your PC) from which the test is controlled. Config files are read from the director machine and result files are written to this machine as well.

To run the TeaStore with the LIMBO HTTP Load Generator, you must do the following (assuming the TeaStore is already up and running):

1. Deploy and start the load generator
2. Create/download a load intensity profile
3. Create/download a request definition script
4. Run the load generator

### 2.1.1 Deploying and starting the Load Generator

First choose a load generator machine. Deploy the HTTP Load Generator Jar (download [here](https://se3.informatik.uni-wuerzburg.de/httploadgenerator/tools.descartes.dlim.httploadgenerator/target/httploadgenerator.jar)) on the load generator machine and start it in load generator mode with the _loadgenerator_ command:

    $ java -jar httploadgenerator.jar loadgenerator

### 2.1.2 Create/Download a Load Intensity Profile

Next, download or create a load intensity profile for your test. To create your own, we recommend using the [LIMBO tool](http://descartes.tools/limbo). You can also simply write your own CSV file. The format and use of LIMBO for load profile creation is documented [here](https://github.com/joakimkistowski/HTTP-Load-Generator#31-creating-a-custom-load-intensity-arrival-rate-profile).

We provide these example load intensity profiles:

* [Low intensity stress test profile](https://github.com/DescartesResearch/teastore/blob/master/examples/httploadgenerator/increasingLowIntensity.csv): A profile with a linearly increasing load intensity for 2 minutes. Intensity increases to up to 100 requests per second. Use this profile if you are getting started.
*  [Medium intensity stress test profile](https://github.com/DescartesResearch/teastore/blob/master/examples/httploadgenerator/increasingMedIntensity.csv): A profile with a linearly increasing load intensity for 2 minutes. Intensity increases to up to 1000 requests per second.
* [High intensity stress test profile](https://github.com/DescartesResearch/teastore/blob/master/examples/httploadgenerator/increasingHighIntensity.csv): A profile with a linearly increasing load intensity for 2 minutes. Intensity increases to up to 2000 requests per second.

Place your load intensity profile on the director machine. For simplicity, the following instructions will assume that you have placed it in the same directory as the _httploadgenerator.jar_.

### 2.1.3 Create/Download a Request Definition Script

The request definition script defines which requests to send. It can create context-sensitive requests based on the responses and is defined in the LUA scripting language. The library functions to be used in the script are documented [here](https://github.com/joakimkistowski/HTTP-Load-Generator#32-scripting-the-requests-themselves).

To start, download one of our TeaStore request profiles and place it on the director machine. For simplicity, place it in the same directory as the _httploadgenerator.jar_.

We provide these two request scripts:

* [RECOMMENDED: Browse Profile](https://github.com/DescartesResearch/teastore/blob/master/examples/httploadgenerator/teastore_browse.lua): A profile that emulates users browsing the store, adding items to their shopping carts and then discarding the carts. Users place no orders and the database remains unchanged. Use this one as your go-to profile.
* [Buy Profile](https://github.com/DescartesResearch/TeaStore/blob/development/examples/httploadgenerator/teastore_buy.lua): A profile that emulates users browsing the store and purchasing items. This profile changes the database over time and may thus lead to less stable behavior.

### 2.1.3 Run the load generator

To run the load generator, place the request definition script, load intensity profile, and _httploadgenerator.jar_ on your director machine and start the _httploadgenerator.jar_ in load generation mode (using the _loadgenerator_ command) on the load generator machine.

You can run the test from your director machine by starting the _httploadgenerator.jar_ in director mode (using the _-director_ command). A typical start command looks like this:

    $ java -jar httploadgenerator.jar director -s 10.1.1.1 -a ./MYLOADINTENSITYPROFILE.csv -l ./MYREQUESTPROFILE.lua -o MYOUTPUTFILENAME.csv -t 256

The example uses the following command-line switches (feel free to use the _director -h_ switch for help):

* _director_ : starts the **d**irector mode (required).
* _-s_ : specifies the addres**s** of the load generator machine. Use comma separated addresses if you use multiple load generator machines.
* _-a_ : specifies the **a**rrival rate file (load intensity profile).
* _-l_ : specifies the **l**ua user profile script.
* _-o_ : specifies the name of the **o**utput result csv file.
* _-t_ : specifies the number of load generation **t**hreads.

## 2.2 JMeter™

The Apache JMeter™ (download the binary [here](https://jmeter.apache.org/download_jmeter.cgi)) application is open source software, a 100% pure Java application designed to load test functional behavior and measure performance.

For stressing the TeaStore we uploaded two scipts: (i) [Browse Profile](https://github.com/DescartesResearch/TeaStore/blob/development/examples/jmeter/teastore_browse.jmx) for the usage of the GUI and (ii) [Browse Profile](https://github.com/DescartesResearch/TeaStore/blob/development/examples/jmeter/teastore_browse_nogui.jmx) for the usage of a command-line. 

### 2.2.1 Run JMeter™ with GUI
First, download the [script](https://github.com/DescartesResearch/TeaStore/blob/development/examples/jmeter/teastore_browse.jmx). Then, open JMeter™ and open teastore_browse.jmx. Afterwards, click on the testplan called TeaStore. Here, 4 variables need to be set:

* _hostname_ : specifies the address of the WebUI or the front load balancer, which handles multiple WebUIs (required). 
* _port_ : specifies the port of the TeaStore (required).
* _num\_user_ : specifies the number of users (required)
* _ramp\_up_ : specifies the time until all users are active (required).

After the setting of the variables, click the _Start_-button. To stop the run, click the _Stop_-button. The default option is that the thread group loops forever. However, a number of loops can be set by _Loop Count_. If a finit number of loops is set, the scipt terminates automatically after the last loop.

The testplan offers a summary report, in which statistics of each request is reported, and a result tree, in which each request is reported.

### 2.2.2 Run JMeter™ with Command-Line
We support also using JMeter™ with a command line. First, download the [script](https://github.com/DescartesResearch/TeaStore/blob/development/examples/jmeter/teastore_browse_nogui.jmx). Then, type the following command, which contains examplary values, into the command-line: 

    $ java -jar ApacheJMeter.jar -t teastore_browse_nogui.jmx -Jhostname 10.1.1.1 -Jport 8080 -JnumUser 10 -JrampUp 1 -l mylogfile.log -n

For the command-line, the following switches are used:

* _-t_ : specifies the jmx user profile scipt (required).
* _-Jhostname_ : specifies the address of the WebUI or the front load balancer, which handles multiple WebUI (required).
* _-Jport_ : specifies the port (required).
* _-JnumUser_ : specifies the number of concurrent users (required).
* _-JrampUp_ : specifies the time until all users are active (required).
* _-l_ : specifies the name of outputfile.
* _-n_ : starts the scipt without the gui (required).

If the switch _-l_ is set, the results of the run are stored in the specified file. The default option is the script loops forever. However, a number of loops can be set. Thus, open the script with the JMeter™ GUI, set _Loop Count_, and save. If a finit number of loops is set, the scipt terminates automatically after the last loop.

# 3. Instrumenting the TeaStore
We provide two ways to monitor the TeaStore. The store can be instrumented manually in code or using an APM tool of your choice. Alternatively, the [docker containers](#32-docker-containers-with-kieker) are already instrumented with [Kieker](http://kieker-monitoring.net/) monitoring, which can be switched on using enviroment variable. These containers can also be [run in Kubernetes](#3211-amqp-logging-in-kubernetes).

## 3.1 Manual Instrumentation
To manually instrument the TeaStore with an APM tool follow the instructions to setup the TeaStore in an [application container](https://github.com/DescartesResearch/teastore/wiki/Getting-Started#deploy-the-teastore-in-java-application-servers) or use the docker containers from [here](https://github.com/DescartesResearch/teastore/wiki/Getting-Started#run-teastore-containers-using-docker). Using such a deployment, the TeaStore can be instrumented just like any other application. For further instruction see the documentation of your APM tool.

## 3.2 Docker containers with Kieker
The docker containers we provide for all services are already instrumented using [Kieker](http://kieker-monitoring.net/). These containers can be found at:

* [`descartesresearch/teastore-registry-kieker`](https://hub.docker.com/r/descartesresearch/teastore-registry-kieker)
* [`descartesresearch/teastore-webui-kieker`](https://hub.docker.com/r/descartesresearch/teastore-webui-kieker)
* [`descartesresearch/teastore-auth-kieker`](https://hub.docker.com/r/descartesresearch/teastore-auth-kieker)
* [`descartesresearch/teastore-persistence-kieker`](https://hub.docker.com/r/descartesresearch/teastore-persistence-kieker)
* [`descartesresearch/teastore-recommender-kieker`](https://hub.docker.com/r/descartesresearch/teastore-recommender-kieker)
* [`descartesresearch/teastore-image-kieker`](https://hub.docker.com/r/descartesresearch/teastore-image-kieker)

### 3.2.1 AMQP Logging
The Kieker-instrumented services per default use an AMQP Server to store the monitoring data. We provide a preconfigured AMQP server container:

* [`descartesresearch/teastore-kieker-rabbitmq`](https://hub.docker.com/r/descartesresearch/teastore-kieker-rabbitmq/)

To start the AMQP container run the following command, which exposes the required ports:

`docker run -p 8080:15672 -d --expose 8080 -p 5672:5672 -p 8081:8080 descartesresearch/teastore-kieker-rabbitmq`

On port 8080 the RabbitMQ Dashboard can be accessed with the username `admin` and the password `nimda`. Here, all connections to the server can be monitored. The monitoring traces of all connected services are saved into a single file and can be accessed at `/logs/` using port 8081. 

To set up the Kieker instrumented services, the regular setup described [here](https://github.com/DescartesResearch/teastore/wiki/Getting-Started#2-run-as-multiple-single-service-containers) is extended by a parameter `RABBITMQ_HOST`, which specifies the IP address of the server running the AMPQ container. This parameter is only required for the monitored services, i.e. WebUI, ImageProvider, Auth, Recommender, and Persistence. Therefore, to set up an instrumented TeaStore version, first you start a standard registry and database:   

`docker run -e "HOST_NAME=10.1.2.3" -e "SERVICE_PORT=10000" -p 10000:8080 -d descartesresearch/teastore-registry`

`docker run -p 3306:3306 -d descartesresearch/teastore-db`

Next, start all other services with their respective `docker run` command. We assume that the registry is running on server 10.1.2.3 on port 10000, the TeaStore services are running on 10.1.2.30, the database at 10.1.2.20:3306 and the AMQP container at 10.1.2.21 (ports are fixed for the AMQP container). The values must be changed accordingly for your setup. 

1. Persistence
	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=1111" -e "DB_HOST=10.1.2.20" -e "DB_PORT=3306" -e "RABBITMQ_HOST=10.1.2.21" -p 1111:8080 -d descartesresearch/teastore-persistence-kieker`
2. Authentication
	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=2222" -e "RABBITMQ_HOST=10.1.2.21" -p 2222:8080 -d descartesresearch/teastore-auth-kieker`
3. Recommender
 	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=3333" -e "RABBITMQ_HOST=10.1.2.21" -p 3333:8080 -d descartesresearch/teastore-recommender-kieker`
4. Image Provider
 	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -e "RABBITMQ_HOST=10.1.2.21" -p 4444:8080 -d descartesresearch/teastore-image-kieker`
5. WebUI
 	`docker run -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=8080" -e "RABBITMQ_HOST=10.1.2.21" -p 8080:8080 -d descartesresearch/teastore-webui-kieker`

The Kieker traces can now be downloaded at [http://10.1.2.21:8081/logs/](http://10.1.2.21:8081/logs/) as a single file containing the monitoring traces for all service instances. To run analysis on the generated Kieker traces, follow the documentation [here](http://eprints.uni-kiel.de/16537/67/kieker-1.12-userguide.pdf).

#### 3.2.1.1 AMQP Logging in Kubernetes

The TeaStore can be deployed with Kieker Monitoring and AMQP Logging in Kubernetes. We provide two Kubernetes yamls to do so. First, the AMQP server must be deployed. It must be online and ready to receive messages when the instrumented TeaStore services are started.

1. To deploy the AMQP server run:  
`$ kubectl create -f https://raw.githubusercontent.com/DescartesResearch/TeaStore/development/examples/kubernetes/teastore-rabbitmq.yaml`

2. Next, deploy the instrumented variant of the TeaStore:  
`$ kubectl create -f https://raw.githubusercontent.com/DescartesResearch/TeaStore/development/examples/kubernetes/teastore-ribbon-kieker.yaml`

As with the non-instrumented setup, the TeaStore WebUI is exposed using *NodeIP* on Port `30080`, you can access the UI using `http://K8S_NODE_IP:30080/tools.descartes.teastore.webui/`. You can download the logs from `http://K8S_NODE_IP:30081/logs/`, also exposed using *NodeIP*.
Again, all deployments, pods and services of the instrumentation infrastructure and the TeaStore itself are labeled with the app=teastore label, making it easy to shutdown everything using `kubectl delete pods,deployments,services -l app=teastore`.

You can watch a short demonstration of the TeaStore running in Kubernetes AMQP Logging on **[YouTube](https://www.youtube.com/watch?v=6OcSNrErzGE&feature=youtu.be)**.

### 3.2.2 Local Logging
In scenarios where no AMQP server is available, logging to a local file can be enabled. To set up service with local logging, the regular setup described [here](https://github.com/DescartesResearch/teastore/wiki/Getting-Started#2-run-as-multiple-single-service-containers) is extended by an "LOG_TO_FILE=true" flag. Additionally, we recommend mounting the log directory inside the container as a volume to make the logs accessible outside the container. This parameter is only required for the monitored services, i.e. WebUI, ImageProvider, Auth, Recommender, and Persistence. Therefore, to set up an instrumented TeaStore version, first you start a standard registry and database:   

`docker run -e "HOST_NAME=10.1.2.3" -e "SERVICE_PORT=10000" -p 10000:8080 -d descartesresearch/teastore-registry`

`docker run -p 3306:3306 -d descartesresearch/teastore-db`

Next, start all other services with their respective `docker run` command. We assume that the registry is running on server 10.1.2.3 on port 10000, the TeaStore services are running on 10.1.2.30 and the database at 10.1.2.20:3306. The values must be changed accordingly for your setup. 

1. Persistence
	`docker run -v /home/myUserName/myFolder:/kieker/logs/ -e "LOG_TO_FILE=true" -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -e "DB_HOST=10.1.2.20" -e "DB_PORT=3306" -p 4444:8080 -d descartesresearch/teastore-persistence-kieker`
2. Authentication
	`docker run -v /home/myUserName/myFolder:/kieker/logs/ -e "LOG_TO_FILE=true" -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -p 4444:8080 -d descartesresearch/teastore-auth-kieker`
3. Recommender
 	`docker run -v /home/myUserName/myFolder:/kieker/logs/ -e "LOG_TO_FILE=true" -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -p 4444:8080 -d descartesresearch/teastore-recommender-kieker`
4. Image Provider
 	`docker run -v /home/myUserName/myFolder:/kieker/logs/ -e "LOG_TO_FILE=true" -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -p 4444:8080 -d descartesresearch/teastore-image-kieker`
5. WebUI
 	`docker run -v /home/myUserName/myFolder:/kieker/logs/ -e "LOG_TO_FILE=true" -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -p 4444:8080 -d descartesresearch/teastore-webui-kieker`

The log files are available in the folder of the mounted volume (here /home/myUserName/myFolder) on the host machines. To run analysis on the generated Kieker traces, follow the documentation [here](http://eprints.uni-kiel.de/16537/67/kieker-1.12-userguide.pdf).

### 3.2.3 Parameter Logging
Teastore offers the possibility to log the values of method call parameters as well as return values using custom kieker probes. As this feature is disabled by default, pass the LOG_PARAMETERS=true flag on container startup in order to enable it. For example:

	docker run -v /home/myUserName/myFolder:/kieker/logs/ -e "LOG_PARAMETERS=true" -e "LOG_TO_FILE=true" -e "REGISTRY_HOST=10.1.2.3" -e "REGISTRY_PORT=10000" -e "HOST_NAME=10.1.2.30" -e "SERVICE_PORT=4444" -e "DB_HOST=10.1.2.20" -e "DB_PORT=3306" -p 4444:8080 -d descartesresearch/teastore-persistence-kieker

This feature works with both file and amqp logging. This feature is currently in beta, so let us know if anything breaks.