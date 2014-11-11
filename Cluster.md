It is recommended to use [Ubuntu 14.04 Server machines](http://releases.ubuntu.com/14.04/).

On each node in the cluster:

1. Add the IP addresses of the machines to the `/etc/hosts` with a unique hostname for each machine.

    ```
    1.1.1.1 iqd0
    1.1.1.2 iqd1
    1.1.1.3 iqd2
    1.1.1.4 iqd3
    ```

1. Install Oracle Java 7:

    ```bash
    sudo apt-get install -y software-properties-common && sudo bash -c "echo oracle-java7-installer shared/accepted-oracle-license-v1-1 select true | /usr/bin/debconf-set-selections" && sudo add-apt-repository -y ppa:webupd8team/java && sudo apt-get update && sudo apt-get install -y oracle-java7-    installer
    ```

1. Install Git.

    ```bash
    sudo apt-get install -y git
    ```

1. Clone the <https://github.com/FTSRG/4store-graph-driver/> repository.

1. Install 4store with the `scripts/4s-install.sh` script.

1. Initialize `/etc/4store.conf` file with the `scripts/4s-init-single-node.sh` script and edit the config file according to the configuration of your cluster. Set the nodes to a semicolon-separated list (avoid spaces) to the hostnames of the nodes.

    ```
    [4s-boss]
    discovery = sole
    nodes = iqd0;iqd1;iqd2;iqd3
    
    [trainbenchmark_cluster]
    port = 7890
    ```

On the client:

1. Use the `scripts/initialize.sh` to download the required Akka dependencies and build the runtime JAR files.

1. Run the IncQuery-D [[Tooling]], choose your architecture file and click the **IncQuery-D: Install (full)** menu.
