## Install development environment

* Run [Oomph Installer](https://wiki.eclipse.org/Eclipse_Oomph_Installer)
  * Product
    * Product Name: Eclipse DSL Tools
    * Product Version: Kepler
  * Projects
    * Select catalog Github.com
    * Add project with resource URI `https://raw.githubusercontent.com/FTSRG/incqueryd/master/hu.bme.mit.incqueryd.tooling/hu.bme.mit.incqueryd.setup/IncQueryD.setup`
    * Double-click project IncQuery-D
  * Variables
    * JRE 1.7 Location: `/usr/lib/jvm/default-java` (YMMV)
* In the newly created & launched Eclipse:
  * Wait for the setup to complete
  * Clean the projects with compile errors
  * Run the `IncQuery-D Tooling` launch configuration

## Running the integration test

* Configure which recipe to use
  * TODO

### Production

* [[Set up your cluster|Cluster]]
* Describe it in an inventory file and specify it
  * TODO
* Run `ITProduction`

### Development

* Run ```hu.bme.mit.incqueryd.runtime/scripts/start.sh```
* Run `ITDevelopment`

## Understand the build

### Modules

The build is done by Maven. The architecture is built up from different projects. Each project has a `scripts/build.sh` script to initiate its build process.

* `arch`, the architecture description metamodel. This is an Eclipse plug-in project. Both the `runtime` and the `tooling` have a dependecy on this project.
* `allocation`, the project for allocating IQD in a cluster.
* `stats`, the project for calculating the statistics required for the allocation optimizer.
* `runtime`, the server-side runtime. This is a pure Maven Java project. The current runtime also uses the `4store-graph-client` project.
* `tooling`, the Eclipse-based tooling. This is a Maven Tycho project, consisting of Eclipse plug-ins and a target platform. The build artifact is an Eclipse update site with the tooling features.

### Continuous integration

Our CI server is available at: <https://build.inf.mit.bme.hu/jenkins/>