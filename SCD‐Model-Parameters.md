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
  <dd> Algorithm for solving a conflict of failure propagation when an agent makes part of several failure chains simultaneously.</dd>

  <dt>* partnerSelectionAlg</dt>
  <dd> Algorithm for managing the trade-off between exploitation and exploration.</dd>

  <dt>* accumulationAlg</dt>
  <dd> Algorithm for accumulates the agents' success rate along the dependence chains to produce the accumulated success rate measure.</dd>

  <dt>* startupValue</dt>
  <dd> The initial value the agents employ to assess their partner when the system is starting.</dd>

  <dt>* accuracyRangeStart</dt>
  <dd> The lower bound for the agents' estimation accuracy.</dd>

  <dt>* accuracyRangeEnd</dt>
  <dd> The upper bound for the agents' estimation accuracy.</dd>

  <dt>* accuracyMaxIteration</dt>
  <dd> The number of iterations required for an agent to achieve the upper bound of its estimation accuracy.</dd>

  <dt>* debugMode</dt>
  <dd> If true, turn on the debug mode.</dd>

  <dt>* dimensionSR</dt>
  <dd> If true, the agents consider the success rate dimension during the partner selection.</dd>

  <dt>* dimensionASR</dt>
  <dd> If true, the agents consider the accumulated success rate dimension during the partner selection.</dd>

  <dt>* dimensionCompetence</dt>
  <dd> If true, the agents consider the competencies of their partners during the partner selection.</dd>
  
  <dt>* dimensionExpectation</dt>
  <dd> If true, the agents consider their expectations during the partner selection.</dd>
</dl>