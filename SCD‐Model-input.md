# Behavior Changes

Socio-cognitive Model (SCD-Model) is a delegation model for simulating task delegation tasks. One of the features is to support the DS-net structure as input to represent the delegation chains created by the agents as they sub-delegate tasks to each other. The scdModel also allows the simulation of dynamic environments where the agents can change their behavior over time. These changes occur based on the dependence relations established in the input DS-nets.

During a simulation, along the iterations, an agent can suffer behavior changes from an good behavior to a bad behavior, and vice-versa. The behavior changes affect the estimation accuracy of the agents and their failure likelihood. Thus, an good-behavior agent can provide a high estimation accuracy and a low failure likelihood. In contrast, a bad-behavior agent tends to make inaccurate estimations about its performance and is likely to fail while executing a task due to its high failure likelihood.

We provide two examples of dynamic environments for simulation. The first is a DS-net built from a tree network topology, presented in Figure 1. On the other hand, the second DS-net is a structure built from random network topology, shown in Figure 2. 

![DS-net structure based on a tree network topology.](https://github.com/jjbaqueta/scdModel/blob/main/treeDSNet.png)
**Figure 1**: DS-net structure based on a _tree network topology_.

![DS-net structure based on a random network topology.](https://github.com/jjbaqueta/scdModel/blob/main/randomDSNet.png)
**Figure 2**: DS-net structure based on a _random network topology_.

Both the DS-nets admit the agents to perform behavior changes over time. Such changes are graduate, changing the agents' behavior over the interaction with the partners. In particular, as shown in Figure 3 and Figure 4, the behavior changes are performed in stages, where the first stage denotes the initial behavior of an agent when the simulation starts, and the last stage indicates the final behavior assumed by the agent before the simulation ends. Note that an agent can begin a simulation by taking a good behavior and ending the simulation with a bad behavior, starting the simulation with a bad behavior and ending with a good behavior, or even keeping a constant behavior over time.

![Behavior changes considering the tree network topology.](https://github.com/jjbaqueta/scdModel/blob/main/treeDSNetOverTime.png)
**Figure 3**: Behavior changes considering the tree network topology.

![Behavior changes considering the random network topology: (a) first change stage, (b) last change stage, and (c) agents that will change their behavior over time.](https://github.com/jjbaqueta/scdModel/blob/main/randomDSNetOverTime.png)
**Figure 4**: Behavior changes considering the random network topology: (a) first change stage, (b) last change stage, and (c) agents that will change their behavior over time.
