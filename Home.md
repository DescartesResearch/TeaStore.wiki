The TeaStore is a micro-service reference and test application developed by the Descartes Research Group at the University of Würzburg. The TeaStore emulates a basic web store for automatically generated, fictitious teas, tea accessories and supplies. As it is primarily a test application, it features UI elements for database generation and service resetting in addition to the store itself. 

The TeaStore is a distributed micro-service application featuring five distinct services plus a registry. Each service may be replicated without limit and deployed on separate devices as desired. Services communicate using REST and using the Netflix "[Ribbon](https://github.com/Netflix/ribbon)" client side load balancer.

The TeaStore is designed to be a reference / test application to be used in benchmarks and tests. Some of its envisioned use-cases are:
* Testing performance model extractors and predictors for distributed applications
* Testing micro-service and cloud management mechanisms, such as multi-tier auto-scalers
* Testing energy efficiency and power prediction and management mechanisms

You can watch a short demonstration of the TeaStore running in Kubernetes with its monitoring environment enabled on **[YouTube](https://www.youtube.com/watch?v=6OcSNrErzGE&feature=youtu.be)**.

## Getting Started

To get started, we recommend running the TeaStore in an environment of your choice. We offer three ways of deploying and running the TeaStore:
* The easiest way: [Run TeaStore Container(s) using Docker](Getting-Started#run-tea-store-containers-using-docker) (Recommended, we also provide [configs for Kubernetes](Getting-Started#3-run-the-teastore-on-a-kubernetes-cluster))
* [Deploy the TeaStore in one or several Java Application Server(s)](Getting-Started#deploy-the-tea-store-in-java-application-servers)
* [Setup and run the TeaStore Development Environment](Getting-Started#setup-and-run-the-tea-store-development-environment)

## TeaStore Architecture and Services
The TeaStore is a micro-service based web application. It features five distinct services and is specifically desined to allow each service to be replicated as desired without functional constraints. Services communicate with each other using Netfix's client side load balancer [Ribbon](https://github.com/Netflix/ribbon). The five servies are as follows:
* _tools.descartes.teastore.webui_: WebUI Service
* _tools.descartes.teastore.auth_: Authentication Service
* _tools.descartes.teastore.recommender_: Recommender Service
* _tools.descartes.teastore.persistence_: Persistence Provider Service
* _tools.descartes.teastore.image_: Image Provider Service

Service register at a separate simple registry, which is provided with the TeaStore. Any service registering with the registry is automatically called by all other services which require it.

Note that the TeaStore does not feature a front-end load balancer for the WebUI. If you want to use multiple WebUI instances, you must configure a front-end load balancer yourself or configure your load driver to use all available WebUI instances.

Also take care to check the common known issues when deploying the TeaStore on our [Troubleshooting page](Troubleshooting).

## Using the TeaStore for Testing and Benchmarking

To use the TeaStore for benchmarking and/or testing, one usually needs at least a load generator. More commonly, a testing harness with integrated load generation is employed. In addition, some instrumentation may be required or useful.

Also note our general comments on [testing and benchmarking using the TeaStore](Testing-and-Benchmarking).

### Testing Harness / Load Generator

The following testing harnesses have been tested for use with the TeaStore. You can find documentation on how to use these load generators in this wiki:

* [LIMBO HTTP load generator](Testing-and-Benchmarking#21-limbo-http-load-generator)
* [JMeter](Testing-and-Benchmarking#22-jmeter)

### Instrumenting the TeaStore

In theory, the TeaStore can be instrumented with any application monitoring solution. You can, of course, also clone the repository and instrument the code yourself (see [Setting up the Development Environment](Getting-Started#setup-and-run-the-tea-store-development-environment)).

For using an application monitoring solution, we recommend using [Kieker](http://kieker-monitoring.net). We provide pre-packaged Docker containers already running Kieker alongside the TeaStore. You can find a description of how to run and use them in our [section on instrumentation](Testing-and-Benchmarking#32-docker-containers-with-kieker).

In certain setups the TeaStore has out-of-the-box support for OpenTracing application monitoring.
Specifically, when deploying the TeaStore in a Kubernetes cluster, that has [Istio](https://istio.io/) installed as _Service Mesh_, traces are generated and collected by Istio.
Of course, for this to work the tracing capabilities in the Istio installation have to be enabled.

## Cite Us

If you use the TeaStore please consider citing us in your work:

    Jóakim von Kistowski, Simon Eismann, Norbert Schmitt, André Bauer, Johannes Grohmann, and Samuel Kounev.
    TeaStore: A Micro-Service Reference Application for Benchmarking, Modeling and Resource Management Research.
    In Proceedings of the 26th IEEE International Symposium on the Modelling, Analysis, and Simulation of
    Computer and Telecommunication Systems, Milwaukee, WI, USA, September 2018, MASCOTS '18.

**Bibtex**:

    @inproceedings{KiEiScBaGrKo2018-MASCOTS-TeaStore,
      author = {J{\'o}akim von Kistowski and Simon Eismann and Norbert Schmitt and Andr{\'e} Bauer and Johannes Grohmann and Samuel Kounev},
      title = {{TeaStore: A Micro-Service Reference Application for Benchmarking, Modeling and Resource Management Research}},
      booktitle = {Proceedings of the 26th IEEE International Symposium on the Modelling, Analysis, and Simulation of Computer and Telecommunication Systems},
      series = {MASCOTS '18},
      year = {2018},
      month = {September},
      location = {Milwaukee, WI, USA},
    }
