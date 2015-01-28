**These are instructions for the master branch. To be replaced when the rewrite is done.**

1. Load the database. On every remote node, set up SSH access for every node as described [here](https://github.com/FTSRG/incqueryd/wiki/Cluster), then run:

    ```bash
cd 4store-graph-driver/scripts
./4s-restart.sh
./4s-import.sh models/railway-xform-1.ttl
    ````
1. Start the Eclipse-based tooling IDE.
1. Create an Inventory Model file that describes your cluster.
1. Create a file with the `rdfiq` extension for defining a query.
1. Define the query in the RDF Pattern Language. Upon saving the query, a recipe file is generated in the `recipes` directory.
1. To execute the query, you need an architecture file which defines the allocation plan for the query. You may define the architecture file in different ways:
    * Right click on the recipe file and allocate it to your infrastructure (described by the the inventory file) or to the local machine.
    * Create the allocation manually. This is pretty time-consuming and it is usually recommended to start off from an existing (e.g. generated) allocation plan.
        1. Create an Arch Model file in the `arch` directory. Choose **Configuration** as the **Model Object**. 
        1. Right click in the **Sample Reflective Ecore Model Editor** and click **Load Resource...**, **Browse Workspace...** and pick the recipe file.
        1. Define the mapping between Rete nodes and processes on machines.
1. Right click the architecture file and run the query with the following commands (see the [[Lifecycle]] phases):
    * Install (Full)
    * Deploy
    * Start
    * Check
1. Inspect the state of the system on the Monitoring Dashboard. On the remote node containing the monitoring server, browse to <http://localhost:8080/dashboard/monitoring.html>.
1. If you don't need the query any more, clean up its resources with the following commands:
    * Stop
    * Uninstall

Note: for these commands, you should always click the file in the **Package Explorer** and **not** in the editor.

### Debugging Queries

The `-debug` switch runs IncQuery-D in a single JVM -- both the coordinator and the Rete nodes run in the same JVM. In this mode, the Eclipse debugger is able to work (e.g. jumping to breakpoint in the `hu.bme.mit.incqueryd.core` project).