# prio

* performance
	* metrics (controllers)
	* local reconf + async
	* deadlocks
* tests

# Odp library

* ~~BaseAgent._applicationTimes, _stepCounter, _roleApplications result in gigantic state space~~ ([324ae5c0](../commit/324ae5c0))
	* ~~consider moving role selection code out of BaseAgent (also see next point)~~
* deadlock avoidance
	* Robots: more than 1 resource in the system
* ~~IController, IReconfigurationStrategy should not inherit IComponent~~ ([f0461ac3](../commit/f0461ac3))
	* ~~fault, analysis modes in compositional controller~~ ([57e6a45c](../commit/57e6a45c), [40bb4342](../commit/40bb4342))
* OdpModelBase / OdpModelBuilder
* implement local reconfiguration
	* microstep parallelism ? --> await, ...
	* CoalitionReconfAgent also uses an IController implementation (state-less)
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

* ~~cleanup of Model & CentralRobotConfiguration~~ ([09e8262c](../commit/09e8262c), [40bb4342](../commit/40bb4342))
	* ~~compositional approach instead of analysis modes~~ ([40bb4342](../commit/40bb4342))
* re-integrate `isReconfPossible` (evtl in Odp?)
* visualization
* Route.Blocked fault?

# Robots OR/AND Odp

* reconfiguration metrics via compositional IController / IReconfStrategy implementation
* document, comment
* unit tests, simulation tests
	* bestehende Tests: DCCA für tolerierbare, nicht-tol. Störungen, Heuristiken; Back-to-Back-testing

# new problems

* `NullReferenceException` in `FaultHelper.UndoActivation()`
* MiniZinc controller problem in `FunctionalTests.Evaluation` ?
* Incorrect minimal critical sets in pill production, especially `ForcedActivationIncompleteDcca`
* excptions: no role found for resource request (in robots)

# possible implementation of capability application
```csharp
interface ICapability {
	void Execute(BaseAgent agent);
	bool IsEquivalentTo(ICapability capability);
	CapabilityType Type { get; }
}
interface ICapabilityHandler<T> where T : ICapability {
	void ApplyCapability(T capability);
}

// separate from ICapability, so we don't have to carry the type parameter everywhere
abstract class Capability<T> : ICapability where T : Capability<T> {
	void Execute(BaseAgent agent) {
		var handler = agent as ICapabilityHandler<T>;
		if (handler == null)
			throw new InvalidOperationException();
		handler.ApplyCapability(this);
	}
}
// maybe provide ProduceCapability, ConsumeCapability subclasses (no additional data)
// but not ProcessCapability (will almost always require application-specific data)

class RobotAgent : ICapabilityHandler<Produce>, ICapabilityHandler<Process>, ICapabilityHandler<Consume>
{
	void ApplyCapability(ProduceCapability c) { ... }
	void ApplyCapability(ProcessCapability c) { ... }
	void ApplyCapability(ConsumeCapability c) { ... }
}
enum CapabilityType { Produce, Process, Consume }
```