## Install development environment

### Eclipse

* Download & run [Oomph Installer](https://wiki.eclipse.org/Eclipse_Oomph_Installer)
  * **Product**
    * **Product Name:** Eclipse for Java Developers
    * **Product Version:** Kepler
  * **Projects**
    * Select catalog **Github.com**
    * Use the **green plus button** to **Add a project to the user project of the selected catalog** with **Resource URI** `https://raw.githubusercontent.com/FTSRG/incqueryd/master/hu.bme.mit.incqueryd.tooling/hu.bme.mit.incqueryd.setup/IncQueryD.setup`
    * Double-click project **IncQuery-D**
  * **Variables**
    * **JRE 1.7 Location**. Typical locations are `/usr/lib/jvm/default-java` or `/usr/lib/jvm/java-7-oracle/` (YMMV)
    * Target Platform: **Kepler**
* In the newly created & launched Eclipse:
  * Wait for the setup & build to complete
  * Clean the projects with compile errors

### IntelliJ IDEA

* **Settings** | **Plugins** | **JetBrains plugins**: install **Scala**
* Clone the repo:

    ```bash
git clone https://github.com/FTSRG/incqueryd.git
cd incqueryd
````
* **Import Project...** | select repo root | Import project from external model: Maven

## Run the integration test

Describe your inventory in a JSON file. (To see how it should look like, run the integration test with an empty inventory file.)

### Development mode without docker (debuggable)

In Eclipse/IDEA:

* Duplicate the *Integration Test - Sample* launch config, make it a local file and change the inventory path to point to the inventory file you created
* Run the following launch configs in order:
  * *Infrastructure Agent*
  * *Actor Service*
  * your clone of the aforementioned integration test launch config

### Development mode with docker

If you use a boot2docker VM, the inventory file must contain its host-only IP, as output by `boot2docker ip`.

#### Prepare

Install docker:

```bash
sudo apt-get install docker.io
```

On Linux Mint, you also have to install some other packages (https://docs.docker.com/installation/ubuntulinux/#troubleshooting):

```bash
sudo apt-get update && sudo apt-get install cgroup-lite apparmor
```

Configure it to run without sudo (http://askubuntu.com/a/477554/42551):

```bash
sudo gpasswd -a ${USER} docker
sudo service docker.io restart
newgrp docker
```

Install Maven 3+:

```bash
sudo apt-get install maven
```

Install the dependencies:

```bash
scripts/resolve-dependencies.sh
```

#### Test

```bash
scripts/build-and-test.sh <inventory path>
```

## Continuous integration

Our CI server is available at: <https://build.inf.mit.bme.hu/jenkins/>