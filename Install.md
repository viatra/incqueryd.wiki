## Runtime

* Clone the `incqueryd` repository and issue the following command:

```bash
scripts/build.sh --resolveDependencies --noTooling
```
* Run the `scripts/initialize.sh` to download the required Akka dependencies and build the runtime JAR files.

## Tooling

* Install [Eclipse Kepler Standard](http://eclipse.org/downloads/packages/eclipse-standard-432/keplersr2)
* Install EMF Core Runtime 2.10 from [this update site](http://download.eclipse.org/modeling/emf/emf/updates/releases) (FIXME why must be this done manually?)
* Install IncQuery-D Tooling from [this update site](https://build.inf.mit.bme.hu/jenkins/job/IncQuery-D/lastSuccessfulBuild/artifact/hu.bme.mit.incqueryd.tooling/hu.bme.mit.incqueryd.tooling.update/target/repository)
