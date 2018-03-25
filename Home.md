The Tea Store is a micro-service reference and test application developed by the Descartes Research Group at the University of Würzburg. The Tea Store emulates a basic web store for automatically generated, fictitious teas, tea accessories and supplies. As it is primarily a test application, it features UI elements for database generation and service resetting in addition to the store itself. 

The Tea Store is a distributed micro-service application featuring five distinct services plus a registry. Each service may be replicated without limit and deployed on separate devices as desired. Services communicate using REST and using the Netflix "[Ribbon](https://github.com/Netflix/ribbon)" client side load balancer.

The Tea Store is designed to be a reference / test application to be used in benchmarks and tests. Some of its envisioned use-cases are:
* Testing performance model extractors and predictors for distributed applications
* Testing micro-service and cloud management mechanisms, such as multi-tier auto-scalers
* Testing energy efficiency and power prediction and management mechanisms

## Getting Started

To get started, we recommend running the Tea Store in an environment of your choice. We offer three ways of deploying and running the Tea Store:
* The easiest way: [Run Tea Store Container(s) using Docker](Getting-Started#run-tea-store-containers-using-docker) (Recommended)
* [Deploy the Tea Store in one or several Java Application Server(s)](Getting-Started#deploy-the-tea-store-in-java-application-servers)
* [Setup and run the Tea Store Development Environment](Getting-Started#setup-and-run-the-tea-store-development-environment)

## Tea Store Architecture and Services
The Tea Store is a micro-service based web application. It features five distinct services and is specifically desined to allow each service to be replicated as desired without functional constraints. Services communicate with each other using Netfix's client side load balancer [Ribbon](https://github.com/Netflix/ribbon). The five servies are as follows:
* _tools.descartes.teastore.webui_: WebUI Service
* _tools.descartes.teastore.auth_: Authentication Service
* _tools.descartes.teastore.recommender_: Recommender Service
* _tools.descartes.teastore.persistence_: Persistence Provider Service
* _tools.descartes.teastore.image_: Image Provider Service

Service register at a separate simple registry, which is provided with the Tea Store. Any service registering with the registry is automatically called by all other services which require it.

Note that the Tea Store does not feature a front-end load balancer for the WebUI. If you want to use multiple WebUI instances, you must configure a front-end load balancer yourself or configure your load driver to use all available WebUI instances.

Also take care to check the common known issues when deploying the Tea Store on our [Troubleshooting page](Troubleshooting).

## Using the Tea Store for Testing and Benchmarking

To use the Tea Store for benchmarking and/or testing, one usually needs at least a load generator. More commonly, a testing harness with integrated load generation is employed. In addition, some instrumentation may be required or useful.

Also note our general comments on [testing and benchmarking using the Tea Store](Testing-and-Benchmarking).

### Testing Harness / Load Generator

The following testing harnesses have been tested for use with the Tea Store. You can find documentation on how to use these load generators in this wiki:

* [LIMBO HTTP load generator](Testing-and-Benchmarking#21-limbo-http-load-generator)
* [JMeter](Testing-and-Benchmarking#22-jmeter)

### Instrumenting the Tea Store

In theory, the Tea Store can be instrumented with any application monitoring solution. You can, of course, also clone the repository and instrument the code yourself (see [Setting up the Development Environment](Getting-Started#setup-and-run-the-tea-store-development-environment)).

For using an application monitoring solution, we recommend using [Kieker](http://kieker-monitoring.net). We provide pre-packaged Docker containers already running Kieker alongside the Tea Store. You can find a description of how to run and use them in our [section on instrumentation](Testing-and-Benchmarking#32-docker-containers-with-kieker).
