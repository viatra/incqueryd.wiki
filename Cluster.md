It is recommended to use [Ubuntu 14.04 Server machines](http://releases.ubuntu.com/14.04/).

## On each node in the cluster

```bash
git clone https://github.com/FTSRG/incqueryd.git
incqueryd/scripts/cluster/configure-node.sh 1.1.1.1;1.1.1.2 # IP addresses of the cluster nodes, separated by semicolons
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
1. Create entries for each node in `~/.ssh/config`.

    ```
Host iqd0
Hostname 1.1.1.1
User root
Port 50022
IdentityFile ~/.ssh/incqueryd_id
    ```
1.  Copy the key to each remote node.

    ```bash
    ssh-copy-id -i ~/.ssh/incqueryd_id -p 50022 1.1.1.1
    ```