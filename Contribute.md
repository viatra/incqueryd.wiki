## Build

Clone the `incqueryd` repository and issue the following command:

```bash
scripts/build.sh --resolveDependencies
```

### Modules

The build is done by Maven. The architecture is built up from different projects in various repositories. Each one has a `scripts/build.sh` script to initiate its build process.

* `arch`, the architecture description metamodel. This is an Eclipse plug-in project. Both the `runtime` and the `tooling` have a dependecy on this project.
* `allocation`, the project for allocating IQD in a cluster.
* `stats`, the project for calculating the statistics required for the allocation optimizer.
* `runtime`, the server-side runtime. This is a pure Maven Java project. The current runtime also uses the `4store-graph-client` project.
* `tooling`, the Eclipse-based tooling. This is a Maven Tycho project, consisting of Eclipse plug-ins and a target platform. The build artifact is an Eclipse update site with the tooling features.

Note: if the build process cannot resolve the `emfjson` dependency, build it from source. Homepage: <https://github.com/ghillairet/emfjson>. Clone URI: <https://github.com/ghillairet/emfjson.git>

### Continuous integration

Our CI server is available at: <https://build.inf.mit.bme.hu/jenkins/>

## Tooling

* Install [Eclipse Kepler for Java and DSL Developers](https://www.eclipse.org/downloads/packages/eclipse-ide-java-and-dsl-developers/keplersr2)
* Increase the heap memory of Eclipse, e.g. add the following arguments to the launcher: `-showlocation -vmargs -Xms2G -Xmx4G -XX:MaxPermSize=256M`
* Install the following plug-ins:
  * <http://download.eclipse.org/technology/m2e/releases>
    * m2e - Maven integration for Eclipse 1.5+ (1.4 will _not_ work as its Tycho Configurator plug-in was removed from the Marketplace)
    * Press `Ctrl`+`3`, navigate to the **m2e Marketplace** and install the **Tycho Configurator**.
  * <http://download.scala-ide.org/sdk/helium/e38/scala210/stable/site>
    * Scala IDE for Eclipse 3.0.3
  * <http://alchim31.free.fr/m2e-scala/update-site/>
    * Maven integration for Scala IDE 0.4.3
* Import existing projects from the `incqueryd` repository (search for nested projects).
* Activate the **IncQuery-D** target platform. The workspace should not contain any compile errors now.
* Run a new Eclipse application with VM arguments `-Xmx1024m -XX:MaxPermSize=512m` or use the `IncQuery-D Tooling.launch` in the `hu.bme.mit.incqueryd.tooling.feature` project.