### Prerequisites

Please stick to these version as much as possible.

* Ubuntu-based 64-bit Linux (e.g. Ubuntu 14.04, Linux Mint 17)
* Oracle JDK 7
* Eclipse Kepler (4.3)

### Build

```bash
git clone https://github.com/FTSRG/rdf-graph-driver.git
rdf-graph-driver/scripts/build.sh

git clone https://github.com/FTSRG/4store-graph-driver.git
4store-graph-driver/scripts/build.sh

git clone https://github.com/FTSRG/incqueryd.git
incqueryd/scripts/build.sh
```

#### Modules

The build is done by Maven. The architecture is built up from different projects in various repositories. Each one has a `scripts/build.sh` script to initiate its build process.

* `arch`, the architecture description metamodel. This is an Eclipse plug-in project. Both the `runtime` and the `tooling` have a dependecy on this project.
* `allocation`, the project for allocating IQD in a cluster.
* `stats`, the project for calculating the statistics required for the allocation optimizer.
* `runtime`, the server-side runtime. This is a pure Maven Java project. The current runtime also uses the `4store-graph-client` project.
* `tooling`, the Eclipse-based tooling. This is a Maven Tycho project, consisting of Eclipse plug-ins and a target platform. The build artifact is an Eclipse update site with the tooling features.

Note: if the build process cannot resolve the `emfjson` dependency, build it from source. Homepage: <https://github.com/ghillairet/emfjson>. Clone URI: <https://github.com/ghillairet/emfjson.git>

### Continuous integration

Our CI server is available at: <https://build.inf.mit.bme.hu/jenkins/>

### Glossary

* Lifecycle phases
  * **install**: installs IncQuery-D on a cluster. There are two ways to achieve this:
    * use the `install.sh` script
    * use the IncQuery-D tooling' "Install" option
  * **deploy**: based on the contents of the architecture file, this
    * generates a configuration descriptor directory (with the appropriate `application.conf` file for each process on every node (e.g. `config-2552`, `config-2553`, etc.).
    * starts the Akka microkernels for every process
  * **start**: 
    * load the model **from** the database (based on the connection string).
    * starts the query based on the architecture file.

### Tooling

#### Run from source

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
* If you wish to contribute to the **runtime**, add the following plug-ins:
  * <http://download.eclipse.org/incquery/updates/release/>
    * EMF-IncQuery 0.8
* If you wish to use the allocation project:
  * ​<http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/>
    * Xcore 1.2.0 (update to 1.2.0, updating to 1.2.1 did not work for me)
  * <http://ghillairet.github.io/p2/>
    * Sesame
* Import existing projects from the `incqueryd` repository (search for nested projects)
* Activate the `IncQuery-D` target platform
* Run a new Eclipse application with VM arguments `-Xmx1024m -XX:MaxPermSize=512m` or use the `IncQuery-D Tooling.launch` in the `hu.bme.mit.incqueryd.tooling.feature` project.

#### Install from the update site

* Install [Eclipse Kepler Standard](http://eclipse.org/downloads/packages/eclipse-standard-432/keplersr2)
* Install EMF Core Runtime 2.10 from [this update site](http://download.eclipse.org/modeling/emf/emf/updates/releases) (FIXME why must be this done manually?)
* Install IncQuery-D Tooling from [this update site](https://build.inf.mit.bme.hu/jenkins/job/IncQuery-D/lastSuccessfulBuild/artifact/hu.bme.mit.incqueryd.tooling/hu.bme.mit.incqueryd.tooling.update/target/repository)

#### Using the tooling IDE

1. Create a `QueryName.rdfiq` file for defining a query.
1. Create a `QueryName.arch` file in the `arch` directory. Choose **Configuration** as the **Model Object**. 
1. Right click in the **Sample Reflective Ecore Model Editor** and click **Load Resource...**, **Browse Workspace...** and pick the `QueryName.recipe` file.

For installing, deploying and starting, you should click the **arch** file in the **Package Explorer** and **not** in the arch editor.

### Troubleshooting

#### How to use multiple SSH keys

1. Create ssh keys as you wish, with or without passphrase
1. Create a file called `config` in your `~/.ssh` directory
1. Insert entries to the `config` file with the hosts and keys you wish to use, e.g.

```
Host localhost
        Hostname localhost
        User YOUR_USER_NAME
        IdentityFile ~/.ssh/ubuntu_key
```
