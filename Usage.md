## Usage

These are the parameters to be passed to the software to run

``` bash
usage: java -jar soo.jar
 -c,--conf <arg>     folder with the configuration files
 -cc,--can <arg>     Indicates the candidate count
 -d,--dim <arg>      Number of dimensions required for simulation
 -g,--gui            GUI to be used or not for the simulation
 -gc,--gen <arg>     Indicates the generation count
 -i,--id <arg>       Task ID
 -M,--mode <arg>     Running mode for the SOO [g, d, r, dr]
 -m,--max <arg>      Maximum number of agents required for simulation
 -o,--opt            Indicates if the optimization is required or not
 -p,--params <arg>   Parameters to be passed to the simulator
 -s,--src <arg>      input folder path
 -se,--seed <arg>    Indicates the seed to be used in the OT
 -st,--sim <arg>     Indicates the the simulation timeout for the OT
 -t,--target <arg>   output folder path
 ```

And this is an example of running command

``` bash
java -jar -M rd /home/cpswarm/SimulationOrchestrator/target/it.ismb.pert.cpswarm.simulation.orchestrator-1.0.0-jar-with-dependencies.jar --id emergency_exit --dim any --max 3 --src /home/cpswarm/launcher_project/Models --target /home/cpswarm/launcher_project/Optimized --conf /home/cpswarm/launcher_project/SimulationConf --opt --gui
```