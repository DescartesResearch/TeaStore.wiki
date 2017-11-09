The Pet Supply Store is a micro-service reference and test application developed by the Descartes Research Group at the University of Würzburg. The Pet Supply Store emulates a basic web store for automatically generated, fictitious pet supplies. As it is primarily a test application, it features UI elements for database generation and service resetting in addition to the store itself. 

The Pet Supply Store is a distributed micro-service application featuring five distinct services plus a registry. Each service may be replicated without limit and deployed on separate devices as desired. Services communicate using REST and using the Netflix "[Ribbon](https://github.com/Netflix/ribbon)" client side load balancer.

The Pet Supply Store is designed to be a reference / test application to be used in benchmarks and tests. Some of its envisioned use-cases are:
* Testing performance model extractors and predictors for distributed applications
* Testing micro-service and cloud management mechanisms, such as multi-tier auto-scalers
* Testing energy efficiency and power prediction and management mechanisms

## Getting Started

To get started, we recommend running the Pet Supply Store in an environment of your choice. We offer three ways of deploying and running the Pet Supply Store:
* The easiest way: [Run Pet Supply Store Container(s) using Docker](Getting-Started#run-pet-supply-store-containers-using-docker) (Recommended)
* [Deploy the Pet Supply Store in one or several Java Application Container(s)](Getting-Started#deploy-the-pet-supply-store-in-java-application-containers)
* [Setup and run the Pet Supply Store Development Environment](Getting-Started#setup-and-run-the-pet-supply-store-development-environment)

## Pet Supply Store Architecture and Services
The Pet Supply Store is a micro-service based web application. It features five distinct services and is specifically desined to allow each service to be replicated as desired without functional constraints. Services communicate with each other using Netfix's client side load balancer [Ribbon](https://github.com/Netflix/ribbon). The five servies are as follows:
* _tools.descartes.petstore.webui_: WebUI Service
* _tools.descartes.petstore.store_: Buisiness Logic Service
* _tools.descartes.petstore.recommender_: Recommender Service
* _tools.descartes.petstore.persistence_: Persistence Provider Service
* _tools.descartes.petstore.image_: Image Provider Service

Service register at a separate simple registry, which is provided with the Pet Supply Store. Any service registering with the registry is automatically called by all other services which require it.

Note that the Pet Supply Store does not feature a front-end load balancer for the WebUI. If you want to use multiple WebUI instances, you must configure a front-end load balancer yourself or configure your load driver to use all available WebUI instances.

Also take care to check the common known issues when deploying the Pet Supply Store on our [Troubleshooting page](Troubleshooting).

## Using the Pet Supply Store for Testing and Benchmarking

To use the Pet Supply Store for benchmarking and/or testing, one usually needs at least a load generator. More commonly, a testing harness with integrated load generation is employed. In addition, some instrumentation may be required or useful.

Also note our general comments on [testing and benchmarking using the Pet Supply Store](Testing-and-Benchmarking).

### Testing Harness / Load Generator

The following testing harnesses have been tested for use with the Pet Supply Store. You can find documentation on how to use these load generators in this wiki:

* [LIMBO HTTP load generator](Testing-and-Benchmarking#21-limbo-http-load-generator)
* [JMeter](Testing-and-Benchmarking#22-jmeter)

### Instrumenting the Pet Supply Store

In theory, the Pet Supply Store can be instrumented with any application monitoring solution. You can, of course, also clone the repository and instrument the code yourself (see [Setting up the Development Environment](Getting-Started#setup-and-run-the-pet-supply-store-development-environment)).

For using an application monitoring solution, we recommend using [Kieker](http://kieker-monitoring.net). We provide pre-packaged Docker containers already running Kieker alongside the Pet Supply Store. You can find a description of how to run and use them in our [section on instrumentation](Testing-and-Benchmarking#32-docker-containers-with-kieker).
