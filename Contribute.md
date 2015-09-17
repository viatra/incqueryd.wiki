## Install development environment

### Eclipse
* Download & run [Oomph Installer](https://wiki.eclipse.org/Eclipse_Oomph_Installer)
  * Configure SSH
    * [Generate & upload SSH keypair](https://help.github.com/articles/generating-ssh-keys/)
    * Set your public key for Oomph with the small key icon
  * **Product**
    * **Product Name:** Eclipse for Java Developers
    * **Product Version:** Luna
  * **Projects**
    * Select catalog **Github.com**
    * Use the **green plus button** to **Add a project to the user project of the selected catalog** with **Resource URI** `https://raw.githubusercontent.com/FTSRG/incqueryd/master/hu.bme.mit.incqueryd.tooling/hu.bme.mit.incqueryd.setup/IncQueryD.setup`
    * Double-click project **IncQuery-D**
  * **Variables**
    * **JRE 1.7 Location**. Typical locations are `/usr/lib/jvm/default-java` or `/usr/lib/jvm/java-7-oracle/` (YMMV)
    * Target Platform: **Luna**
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

### Prepare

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

Build the dependencies and IncQuery-D:

```bash
cd scripts
./resolve-dependencies.sh
./build.sh
```

### Test

#### Eclipse

* Run `scripts/build.sh`
* Run `hu.bme.mit.incqueryd.runtime/scripts/start.sh`
* Run the *Integration Test* launch config
* Run `hu.bme.mit.incqueryd.runtime/scripts/stop.sh`

##### Remote debugging

* Place breakpoints in code that will be run remotely
* Place a breakpoint after actor system creation in integration test
* Debug integration test
* When execution stopped, start the remote debug launch configs
* Resume execution

#### Command line

* Run `scripts/build-and-test.sh`

## Continuous integration

Our CI server is available at: <https://build.inf.mit.bme.hu/jenkins/>