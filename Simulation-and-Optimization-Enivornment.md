# Simulation and Optimization Environment architecture

The distributed architecture of the Simulation and Optimization Environment uses a network socket-based approach to allow distribution of the Simulation Tools (ST)s among different machines, called Simulation Servers (SS)s. The communication is managed by a central broker, which keeps track of the available STs. For the discovery of the Simulation Managers (SM)s, this architecture introduces a setup phase, where the STs, through their SMs, announce themselves and their capabilities. This allows the other tools to maintain an updated list of available STs, also during the optimization phase. The architecture is based on a distributed approach: the Optimization Tool (OT) sends
the controller to the STs, avoiding the exchange of messages between them. The STs can thus perform the
simulation stand-alone, without the need to interact with the OT, during the simulation. This reduces
considerably the number of exchanged messages.
This architecture is composed of four main components, as shown in the figure below:
*  The previously mentioned OT, which is responsible for performing the evolutionary optimization.
*  Several STs, distributed on different machines, called SSs, each one wrapped by a SM. This latter
component is a software layer installed on the SS that implements the network interface and acts as a
client that connects the ST to the broker. This allows the {OT to communicate with the STs, without
knowing the exact type of ST used.
*  The SOO oversees all the SMs and coordinating the simulation and optimization tasks. It maintains a list of available SMs, together with the capabilities of the STs that they wrap. When it is launched, the user can indicate the requirements for the ST to be used, like dimensionality or minimum CPS cardinality. In this way, the SOO can select SMs that fulfil
the requirements.
*   Finally, the broker that handles all communication between the other components.

Thhis figure shows the network-based architecture consisting of the components SOO, broker, OT, and SSs.

![architecture](https://user-images.githubusercontent.com/1467335/65261923-88ee0680-db09-11e9-9a8a-5cc5683b11b9.png)


