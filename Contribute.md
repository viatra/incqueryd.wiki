## Install development environment

* Run [Oomph Installer](https://wiki.eclipse.org/Eclipse_Oomph_Installer)
  * **Product**
    * **Product Name:** Eclipse DSL Tools
    * **Product Version:** Kepler
  * **Projects**
    * Select catalog **Github.com**
    * Use the **green plus button** to **Add a project to the use project of the selected catalog**. Set the **Resource URI** to  `https://raw.githubusercontent.com/FTSRG/incqueryd/issues/35/hu.bme.mit.incqueryd.tooling/hu.bme.mit.incqueryd.setup/IncQueryD.setup`
    * Double-click project **IncQuery-D**
  * **Variables**
    * **JRE 1.7 Location**. Typical locations are `/usr/lib/jvm/default-java` and `/usr/lib/jvm/java-7-oracle/` (YMMV)
* In the newly created & launched Eclipse:
  * Wait for the setup to complete
  * Clean the projects with compile errors

## Run the integration test

### Development

* Build the runtime (you have to do this after every code change, Eclipse's incremental build is not enough):
```
cd <git repo root>
mvn clean install
```
* Run the Infrastructure Agent in one of the following ways:
  * Run the *Infrastructure Agent* launch config
  * ```hu.bme.mit.incqueryd.runtime/scripts/start.sh```
* Run the integration test in one of the following ways:
  * Run the *Integration Test (Development)* launch config
  * ```hu.bme.mit.incqueryd.test/scripts/test.sh```

### Production

* [[Set up your cluster|Cluster]]
* Describe it in an inventory file and specify it
  * TODO
* Run `ITProduction` as JUnit test

## Continuous integration

Our CI server is available at: <https://build.inf.mit.bme.hu/jenkins/>