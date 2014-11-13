It is recommended to use [Ubuntu 14.04 Server machines](http://releases.ubuntu.com/14.04/).

## On each node in the cluster

1. Install SSH server.

   ```bash
   sudo apt-get install -y ssh
   ```

1. Add the IP addresses of the machines to the `/etc/hosts` with a unique hostname for each machine.

    ```
    1.1.1.1 iqd0
    1.1.1.2 iqd1
    1.1.1.3 iqd2
    1.1.1.4 iqd3
    ```

1. Install Oracle Java 7.

    ```bash
    sudo apt-get install -y software-properties-common && sudo bash -c "echo oracle-java7-installer shared/accepted-oracle-license-v1-1 select true | /usr/bin/debconf-set-selections" && sudo add-apt-repository -y ppa:webupd8team/java && sudo apt-get update && sudo apt-get install -y oracle-java7-installer
    ```

1. Install Git.

    ```bash
    sudo apt-get install -y git
    ```

1. Install 4store.

    ```bash
    git clone https://github.com/FTSRG/4store-graph-driver
    4store-graph-driver/scripts/4s-install.sh
    ```

1. Run `4store-graph-driver/scripts/4s-init-single-node.sh`. This will create the `/etc/4store.conf` file. Edit it according to the configuration of your cluster. Set the nodes to a semicolon-separated list (avoid spaces) to the hostnames of the nodes.

    ```
    [4s-boss]
    discovery = sole
    nodes = iqd0;iqd1;iqd2;iqd3
    
    [trainbenchmark_cluster]
    port = 7890
    ```

## Set up SSH access on the client

1. Generate a **passphraseless** SSH key for IncQuery-D.

    ```bash
ssh-keygen -f ~/.ssh/incqueryd_id    
    ```
1. Make sure `~/.ssh/config` exists and it has the right permissions.

    ```bash
cd ~/.ssh
touch config
chmod 600 config
    ```
1. Create an entry for the key in `~/.ssh/config`.

    ```
Host localhost
Hostname localhost
User thsoft
IdentityFile ~/.ssh/incqueryd_id
    ```
1.  Copy the key to each remote node.

    ```bash
    cd ~/.ssh
    ssh-copy-id -i incqueryd_id 1.1.1.1
    ssh-copy-id -i incqueryd_id 1.1.1.2
    ssh-copy-id -i incqueryd_id 1.1.1.3
    ssh-copy-id -i incqueryd_id 1.1.1.4
    ```
    Note: if your remote machine is a VirtualBox VM, follow [these instructions](http://wiredrevolution.com/virtualbox/setup-ssh-access-between-virtualbox-host-and-guest-vms) to be able to access it via SSH.