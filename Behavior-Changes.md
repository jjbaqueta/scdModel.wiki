This page presents some examples of Dependence Situation Networks (DS-nets), considering an example of a dynamic environment where DS-nets are employed to express the agents' social behavior changes over time.

## Dynamic Environment

As the agents interact with one another, they can suffer behavior changes from good to bad behavior and vice-versa. These changes can affect the estimation accuracy of the agents and their failure likelihood. A good-behavior agent provides a high estimation accuracy (_satisfaction guarantee_) and a low failure likelihood (_success guarantee_). In contrast, a bad-behavior agent tends to make inaccurate estimations about its performance and is likely to fail while executing a task due to its high failure likelihood. Based on this scenario, we provide two distinct DS-net topologies (_tree topology_ and _random network topology_) to simulate the task delegation considering such conditions. Both are composed of 85 agents that are connected through AND- and OR-dependencies. These examples are available in <a href="https://github.com/jjbaqueta/scdModel/tree/main/DSNet_examples">DS-net examples</a>.

### Tree Topology

In this DS-net, the agents' connections are established based on a tree structure, as presented in Figure 1.

![DS-net structure based on a tree network topology.](https://github.com/jjbaqueta/scdModel/blob/main/DSNet_examples/treeDSNet/treeDSNet.png)
**Figure 1**: DS-net structure based on a tree network topology (<a href="https://github.com/jjbaqueta/scdModel/blob/main/DSNet_examples/treeDSNet/treeDSNet.png">image</a>).

### Random Network Topology

In this case, the agents' connections are established based on a random network structure, as presented in Figure 2.

![DS-net structure based on a random network topology.](https://github.com/jjbaqueta/scdModel/blob/main/DSNet_examples/randomDSNet/randomDSNet.png)
**Figure 2**: DS-net structure based on a random network topology (<a href="https://github.com/jjbaqueta/scdModel/blob/main/DSNet_examples/randomDSNet/randomDSNet.png">image</a>).

### Agents' behavior

Both the DS-nets admit the agents to perform behavior changes over time. Such changes are graduate, changing the agents' behavior over the interactions with their partners. In particular, as shown in Figure 3 and Figure 4 (tree network topology and random network topology, respectively), the behavior changes are performed in stages, where the first stage denotes the initial behavior of the agents when the simulation starts, and the last stage indicates the final behavior assumed by the agents when the simulation ends. Note that an agent can begin a simulation by taking a good behavior and ending the simulation with a bad behavior, starting the simulation with a bad behavior and ending with a good behavior, or keeping a constant behavior over time. Agents not marked with a behavior change pattern might randomly improve or worsen their behavior over time.

![Behavior changes considering the tree network topology.](https://github.com/jjbaqueta/scdModel/blob/main/DSNet_examples/treeDSNet/treeDSNetOverTime.png)
**Figure 3**: Behavior changes considering the tree network topology: (a) first network's stage, (b) last network's stage, and (c) behavior change patterns (<a href="https://github.com/jjbaqueta/scdModel/blob/main/DSNet_examples/treeDSNet/treeDSNetOverTime.png">image</a>).

<p align="center">
<img src="https://github.com/jjbaqueta/scdModel/blob/main/DSNet_examples/randomDSNet/randomDSNetOverTime.png" width=60% height=60%/>
</p>

**Figure 4**: Behavior changes considering the random network topology: (a) first network's stage, (b) last network's stage, and (c) behavior change patterns (<a href="https://github.com/jjbaqueta/scdModel/blob/main/DSNet_examples/randomDSNet/randomDSNetOverTime.png">image</a>).
