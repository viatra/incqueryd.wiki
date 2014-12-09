Prerequisite: a Linux distribution with APT. Recommended: [Ubuntu 14.04 Server](http://releases.ubuntu.com/14.04/).

On each node in the cluster:

```bash
source <(curl -s https://raw.githubusercontent.com/FTSRG/incqueryd/issues/35/hu.bme.mit.incqueryd.runtime/hu.bme.mit.incqueryd.bootstrapagent/start.sh)
```    

# Deprecated

## On each node in the cluster

```bash
wget https://build.inf.mit.bme.hu/jenkins/job/IncQuery-D_Runtime/lastSuccessfulBuild/artifact/scripts/cluster/*zip*/cluster.zip
unzip cluster.zip
cd cluster
./configure-node.sh 192.168.27.128 # IP addresses of the cluster nodes, separated by semicolons
```

## Set up SSH access on the client

1. Generate a **passphraseless** SSH key for IncQuery-D.

    ```bash
ssh-keygen -f ~/.ssh/incqueryd_id    
    ```
1.  Copy the key to each remote node.

    ```bash
    ssh-copy-id -i ~/.ssh/incqueryd_id -p 50022 root@192.168.27.128
    ```

    The password is `root`.

1. Make sure `~/.ssh/config` exists and it has the right permissions.

    ```bash
cd ~/.ssh
touch config
chmod 600 config
    ```
1. Create entries for each node in it.

    ```
Host 192.168.27.128
HostName 192.168.27.128
User root
Port 50022
IdentityFile ~/.ssh/incqueryd_id
    ```