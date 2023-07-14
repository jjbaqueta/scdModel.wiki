This page presents some details about the parameters that can be configured to simulate task delegation through the Social-Cognitive Dependence Model (SCD-Model). The simulator allows the configuration of several input parameters defined based on a JSON file (<a href="https://github.com/jjbaqueta/scdModel/blob/main/inputs/config/simulator_config.json">simulator_config.json</a>). The complete list of input parameters is presented in the following:

<dl>
  <dt>* numberOfIterations</dt>
  <dd> The number of times the agents will repeat the partner selection process over time.</dd>
  
  <dt>* memoryCapacity</dt>
  <dd> The number of memory slots per agent for allocating impressions.</dd>

  <dt>* imageWeight</dt>
  <dd> The weight assigned to an agent's social image during the partner selection stage.</dd>

  <dt>* reputationWeight</dt>
  <dd> The weight assigned to an agent's reputation during the partner selection stage.</dd>

  <dt>* referenceWeight</dt>
  <dd> The weight assigned to an agent's references during the partner selection stage.</dd>

  <dt>* penalizationDiscount</dt>
  <dd> Penalization degree applied to agents in case of failure. The full penalization is applied by assigning 0 to this parameter; otherwise, the agents are partially penalized based on their position in the failure chain.
  </dd>

  <dt>* failurePropagationAlg</dt>
  <dd> Algorithm for solving a conflict of failure propagation when an agent makes part of several failure chains simultaneously:
       <ul>
           <li>
                <em>LOWEST_PENALIZATION</em>: returns the partner's position with the highest index among the conflicting failure chains;
           </li>
           <li>
                <em>HIGHEST_PENALIZATION</em>: returns the partner's position with the lowest index among the conflicting failure chains.
           </li>
       </ul>
  </dd>

  <dt>* partnerSelectionAlg</dt>
  <dd> Algorithm for managing the trade-off between exploitation and exploration, when the probability of exploration is 1, means that a given agent will choose its partners randomly, whereas 0 indicates that the agent will select the partners that have produced the best rewards so far:
       <ul>
           <li>
                <em>STATIC_EGREEDY</em>: the probability of exploration is constant, defined by a random value between 0.1 and 0.05 (<a href="https://medium.com/analytics-vidhya/multi-armed-bandits-part-1-epsilon-greedy-algorithm-with-python-code-534b9e2abc9">Epsilon-Greedy Algorithm</a>);
           </li>
           <li>
                <em>DYNAMIC_EGREEDY</em>: the probability of exploration decreases over time as the agent interacts with their partners, starting at 0.5 and reducing linearly based on the number of interactions between the agent and a given partner (<a href="https://medium.com/analytics-vidhya/multi-armed-bandits-part-1-epsilon-greedy-algorithm-with-python-code-534b9e2abc9">Epsilon-Greedy Algorithm</a>);
           </li>
           <li>
                <em>UCB</em>: the probability of exploration is controlled through the confidence interval of the algorithm <a href="https://towardsdatascience.com/multi-armed-bandits-upper-confidence-bound-algorithms-with-python-code-a977728f0e2d">Upper Confidence Bound (UCB)</a>.
           </li>
       </ul>
  </dd>

  <dt>* accumulationAlg</dt>
  <dd> Algorithm for accumulates the agents' success rate along the dependence chains to produce the accumulated success rate measure:
       <ul>
           <li>
                <em>SUM</em>: the sum of the individual success rate of the agents along a delegation chain results in the accumulated success rate of such a chain;
           </li>
           <li>
                <em>PRODUCT</em>: the product of the individual success rate of the agents along a delegation chain results in the accumulated success rate of such a chain;
           </li>
           <li>
                <em>PROBABILISTIC_SUM</em>: the probabilistic sum of the individual success rate of the agents along a delegation chain results in the accumulated success rate of such a chain.
           </li>
       </ul>
  </dd>

  <dt>* startupValue</dt>
  <dd> The initial value the agents employ to assess unknown partners (<em>e</em>.<em>g</em>., 1 implies that unknown partners are initially seen as trustworthy, 0.5 means the agents partially trust unknown partners, and 0 means that unknown agents are initially seen as untrust).
  </dd>

  <dt>* accuracyRangeStart</dt>
  <dd> The lower bound for the agents' estimation accuracy.</dd>

  <dt>* accuracyRangeEnd</dt>
  <dd> The upper bound for the agents' estimation accuracy.</dd>

  <dt>* accuracyMaxIteration</dt>
  <dd> The number of iterations required for an agent to achieve the upper bound of its estimation accuracy.</dd>

  <dt>* debugMode</dt>
  <dd> If true, the debug mode is turned on.</dd>

  <dt>* dimensionSR</dt>
  <dd> If true, the agents consider the success rate dimension during the partner selection. It requires a weight assignment, indicating its relevance regarding the other model dimensions⁕.</dd>

  <dt>* dimensionASR</dt>
  <dd> If true, the agents consider the accumulated success rate dimension during the partner selection. It requires a weight assignment, indicating its relevance regarding the other model dimensions⁕.</dd>

  <dt>* dimensionCompetence</dt>
  <dd> If true, the agents consider the competencies of their partners during the partner selection. It requires a weight assignment, indicating its relevance regarding the other model dimensions⁕.</dd>
  
  <dt>* dimensionExpectation</dt>
  <dd> If true, the agents consider their expectations during the partner selection. It requires a weight assignment, indicating its relevance regarding the other model dimensions⁕.</dd>
</dl>

⁕ The sum of the weights assigned to each model dimension must be less or equal to 1.