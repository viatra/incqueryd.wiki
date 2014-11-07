* **install**: installs IncQuery-D on a cluster. There are two ways to achieve this:
    * use the `install.sh` script
    * use the IncQuery-D tooling's "Install" option
* **deploy**: based on the contents of the architecture file, this
    * generates a configuration descriptor directory (with the appropriate `application.conf` file for each process on every node (e.g. `config-2552`, `config-2553`, etc.).
    * starts the Akka microkernels for every process
* **start**: 
    * load the model **from** the database (based on the connection string).
    * starts the query based on the architecture file.
