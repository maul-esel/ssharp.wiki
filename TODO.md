# prio

* performance
	* metrics (controllers)
	* local reconf + async
	* deadlocks
* tests

# Odp library

* ~~BaseAgent._applicationTimes, _stepCounter, _roleApplications result in gigantic state space (see below)~~ ([324ae5c0](../commit/324ae5c0))
	* ~~consider moving role selection code out of BaseAgent (also see next point)~~
* deadlock avoidance
	* Robots: more than 1 resource in the system
* IController, IReconfigurationStrategy should not inherit IComponent
	* fault, analysis modes in compositional controller
* OdpModelBase / OdpModelBuilder
* implement local reconfiguration
	* microstep parallelism ? --> await, ...
* remove BaseAgent.State ? <-->  maybe remove BaseAgent.ID, or improve
* ~~consider removing TTask parameter~~ ([8dabd10a](../commit/8dabd10a))
* ~~consider removing TAgent parameter~~ ([88d7067b](../commit/88d7067b))
* 3 capability subclasses (produce, process, consume)
	* invariants
	* Capability.Execute() invokes BaseAgent.Produce(), .Process(), .Consume()
* restrict access to allocatedRoles (?)
* bool ICapability.IsEquivalentTo(ICapability)
* ~~BaseAgent.InvariantPredicate: replace by type (class / struct?) with name, for debugging purposes~~
* initial configuration problematic
	* time -- beginning, or during "runtime" of the system? (in specified step?)
	* algorithm -- PhD thesis: local config algorithm bad for initial conf in some situations (robot cell)
	* common initial scheduling component?
* verify new configurations, using invariant predicates (consistency predicates)
* state space size, state vector optimization

# Robots case study

* cleanup model class
* cleanup of Model & CentralRobotConfiguration
	* compositional approach instead of analysis modes
		* based on IController or IReconfStrategy implementations:
			* different reconf strategy instances for each agent?
			* analysis modes with distributed reconf as well?
			* faulty reconfiguration -- there should probably be only one such fault (not one per agent, see 1. point)
			* intended behaviour: is it ok if subsequent (unnecessary, stepCounter > max || _hasReconfed) reconfigurations remove previous role allocations? (when based on IController)
	* 1 IController instance per system, 1 ReconfStrategy per Agent
	* CoalitionReconfAgent also uses an IController implementation (state-less)
	* re-integrate `isReconfPossible` (evtl in Odp?)
* visualization
* Route.Blocked fault?

# Robots OR/AND Odp

* reconfiguration metrics via compositional IController / IReconfStrategy implementation
* document, comment
* unit tests, simulation tests
	* bestehende Tests: DCCA für tolerierbare, nicht-tol. Störungen, Heuristiken; Back-to-Back-testing

# gigantic state space -- fair role selection

`_roleApplications` is counted up, whenever a role is chosen; the chosen role's _applicationTime is set to the new value.
To choose a role, the fitness function `f(role) = _roleApplications - _applicationTime[role]` is used.
This might be replaceable by implementing a "round robin" list of roles (select first applicable role, move it to end of list).
Alternatively, counting up each role's `f(role) = _timeSinceLastApplication` is an option, due to fairness these values are finite
(but state space still large in both cases).
Also take into account the potential for alternate fitness functions (see PhD thesis).

`_timeStamp` is counted up each step; current value is saved when new resource requests created.
When choosing roles, and multiple roles have the same fitness value, prefer roles where the corresponding resource request is older
(assuming current time for production roles, which have no resource request).
This should be replaceable by taking the insertion order of the resource requests into account.
(With the current fitness function, there's never a case where 2 roles have the same fitness anyway)