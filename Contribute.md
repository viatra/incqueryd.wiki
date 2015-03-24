## Install development environment

### Eclipse

* Download & run [Oomph Installer](https://wiki.eclipse.org/Eclipse_Oomph_Installer)
  * **Product**
    * **Product Name:** Eclipse DSL Tools
    * **Product Version:** Kepler
  * **Projects**
    * Select catalog **Github.com**
    * Use the **green plus button** to **Add a project to the user project of the selected catalog**
    * Set the **Resource URI** to `https://raw.githubusercontent.com/FTSRG/incqueryd/issues/35/hu.bme.mit.incqueryd.tooling/hu.bme.mit.incqueryd.setup/IncQueryD.setup`
    * Double-click project **IncQuery-D**
  * **Variables**
    * **JRE 1.7 Location**. Typical locations are `/usr/lib/jvm/default-java` or `/usr/lib/jvm/java-7-oracle/` (YMMV)
* In the newly created & launched Eclipse:
  * Wait for the setup to complete
  * Clean the projects with compile errors

### IntelliJ IDEA

* **Settings** | **Plugins** | **JetBrains plugins**: install **Scala**
* Clone the repo:

    ```bash
git clone https://github.com/FTSRG/incqueryd.git
cd incqueryd
git checkout issues/35
````
* **Import Project...** | select repo root | Import project from external model: Maven

## Run the integration test

### Development mode without docker (debuggable)

In Eclipse/IDEA:

* Duplicate the *Integration Test - Sample* launch config, make it a local file and change the IP address to yours.
* Run the following launch configs in order:
  * *Infrastructure Agent*
  * *Actor Service*
  * your clone of the aforementioned integration test launch config

### Development mode with docker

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

Install the dependencies:

```bash
scripts/resolve-dependencies.sh
```

#### Test

```bash
scripts/build-and-test.sh <your IP>
```

On Mac OS X, the IP must be the host-only IP of the boot2docker VM, as output by `boot2docker ip`.

## Continuous integration

Our CI server is available at: <https://build.inf.mit.bme.hu/jenkins/>