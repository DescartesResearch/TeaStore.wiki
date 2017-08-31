You may want to test and benchmark using the Pet Supply Store for all kinds of purposes. This section thus provides a guide about some of the existing and recommended deployment, load generation, and instrumentation options that you may want to use when testing.

# 1. Deploying the Pet Supply Store for Testing

In general, the three deployment options described on the [Getting Started](Getting-Started) page apply. We offer three ways of deploying and running the Pet Supply Store:
* The easiest way: [Run Pet Supply Store Container(s) using Docker](Getting-Started#run-pet-supply-store-containers-using-docker) (Recommended)
* [Deploy the Pet Supply Store in one or several Java Application Container(s)](Getting-Started#deploy-the-pet-supply-store-in-java-application-containers)
* [Setup and run the Pet Supply Store Development Environment](Getting-Started#setup-and-run-the-pet-supply-store-development-environment)

We recommend using the Docker deployment, as it is the easiest. We also provide instrumented Containers (using [Kieker](http://kieker-monitoring.net)) that may be useful when requiring additional instrumentation. Manual deployment in application containers is primarily necessary, if you are using specialized or modified application containers for your tests. Setting up the development environment is only necessary if you intend to modify the code.

# 2. Generating Load

## 2.1 LIMBO HTTP Load Generator

## 2.2 JMeter

# 3. Instrumenting the Pet Supply Store