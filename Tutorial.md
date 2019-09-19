### Preliminary steps

This tutorial assumes that:
- You have installed on your machine or in the cloud one instance of an XMPP server. This software has been tested with [Openfire](https://www.igniterealtime.org/projects/openfire/) and [Tigase](https://tigase.net/). For a complete list of available XMPP servers see [here](https://xmpp.org/software/servers.html). 
- You have docker running on your machine.
- For the deployment of the Simulators, you have access to a [Kubernetes](https://kubernetes.io/) cluster and you have setup the KUBECONFIG environment variable to the path of a valid Kubernetes config file).
- The SOO is launched using [CPSwarm Launcher](https://github.com/cpswarm/launcher)

### Steps

Start cloning the project in your environment from the CPSwarm [github repository](https://github.com/cpswarm/SimulationOrchestrator.git).


Then you have to remove the configuration files from the git index, with the following commands.

``` bash
git update-index --skip-worktree src/main/resources/orchestrator.xml
git update-index --skip-worktree src/main/resources/frevoConfiguration.json
```

Then you can open the src/main/resources/orchestrator.xml file and configure it, setting your values:

``` xml
  <serverURI>123.123.123.123</serverURI> 
```
Use this tag to set the IP/URI of the XMPP server that you want to use.

``` xml
  <serverName>pippo.pluto.it</serverName> 
```
Use this tag to set the name of the XMPP server that you want to use.

``` xml
  <username>orchestrator</username> 
```
Use this tag to set username to be used to connect to the XMPP Server

``` xml
  <serverPassword>server</serverPassword> 
```
Use this tag to set the password to be used by the manager to connect (it is a temporary solution).

``` xml
  	<optimizationUser>frevo</optimizationUser>   
```
Use this tag to set the JID used by the Optimization Tool.
 
``` xml
  <monitoring>true</monitoring> 
```
Use this tag to set enable/disable the monitoring of the optimization process, done through MQTT. If it set to true, the manager will publish a new event, each time the one simulation is concluded.

``` xml
  <mqttBroker>tcp://123.123.123.123:1883</mqttBroker> 
```
Use this tag to set MQTT broker leveraged to publish the monitoring events if monitoring is set to true. 

``` xml
  <configEnabled>true</configEnabled> 
```
Use this tag to indicate if the configuration of the simulators has to be done or not. 

``` xml
  <startingTimeout>30000</startingTimeout> 
```
Use this tag to indicate the waiting time for new Simulation Managers. 

``` xml
  <localOptimization>false</localOptimization> 
```
Use this tag to indicate if the Optimization Tool has to be launched by the SOO (true) or not (false). 

``` xml
  <optimizationToolPath>/home/Desktop/frevo.xmpp-0.0.1-SNAPSHOT-jar-with-dependencies.jar</optimizationToolPath> 
```
Use this tag to indicate the path of the Optimization Tool executable, to launch it if LocalOptimization=true. 

``` xml
  <optimizationToolPassword>blah</optimizationToolPassword> 
```
Use this tag to indicate the password of the Optimization Tool, needed if LocalOptimization=true (it is a temporary solution). 

Then, you can proceed to modify the Optimization Tool configuration file (if needed), open the file Then you can open the src/main/resources/frevoConfiguration.json file and configure it. Particularly, here you have to configure:

``` json
 simulationTimeoutSeconds 
```
Timeout after which the simulation is considered as failed. 

``` json
 generationCount
```
Number of generations used for the optimization.

``` json
 candidateCount 
```
Number of candidates tested for each generation during the optimization.

Now that you have configured it, you can create the docker instance, running this command:

``` bash
docker build . --tag soo 
```

Then you have to create the docker container to run the SOO, with also the certificate to be used (for an example of this bundle, see: soo-runner):

``` bash
FROM soo:latest 
```

In the Docker file, set the command to run as

```
ENTRYPOINT ["java", "-jar", "/home/target/it.ismb.pert.cpswarm.simulation.orchestrator-1.0.0-jar-with-dependencies.jar"]
CMD ["--id", "emergency_exit", "--dim", "2d", "--max", "8", "--opt", "--src", "/home/Desktop/cpswarm/", "--target", "/home/Desktop/cpswarm/optimized/", "--conf", "/home/Desktop/conf/"]
```

In this way, it will be possible to pass to the SOO all the required parameters

The docker container then will be launchable using the [CPSwarm Launcher](https://github.com/cpswarm/Launcher)