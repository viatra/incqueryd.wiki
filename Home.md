### Prerequisites

Please stick to these version as much as possible.

* Ubuntu-based 64-bit Linux (e.g. Ubuntu 14.04, Linux Mint 17)
* Oracle JDK 7
* Eclipse Kepler (4.3)

### Guides

* [[Build]]
* [[Tooling]]
* [Setting up a cluster](Cluster)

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
