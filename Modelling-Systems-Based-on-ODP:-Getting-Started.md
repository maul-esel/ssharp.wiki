Distributed systems following the **Organic Design Pattern** can be modeled using the `SafetySharp.Odp` library which provides a common base for all such models. By implementing the Observer/Controller part of the system, it allows the user to focus on the functional part. In the following, a simple guideline to using this library is presented.

## Basics
### 1. Capabilities
The capabilities of the system's agents are modeled as classes implementing the `ICapability` interface. Currently, this is simply an empty marker interface.

**Note:** In the future, this will likely include a `bool IsEquivalentTo(ICapability)` method, allowing the library to distinguish between semantic and reference equality. For now, implementing classes should override `Object.Equals(object)`.

Since there are usually a number of different capability types, there can of course be different implementations of this interface in the model.

### 2. Tasks
Tasks are classes implementing the `ITask` interface:
```csharp
interface ITask {
    ICapability[] RequiredCapabilities { get; }
}
```
Usually there's only on task *type* in the system. There can be of course different instances, with different required capabilities or other data.

### 3. Resources
Resources inherit from the abstract `Resource<TTask>` class, where `TTask` is the system's task type.

### 4. Agents
The most important part of the model are of course the agents the system consists of. To implement an agent, inherit from `BaseAgent<TAgent, TTask>`. `TTask` is of course the type of task the agent is involved in completing. `TAgent` on the other hand should be the `BaseAgent` subclass itself:

```csharp
class MyAgent : BaseAgent<MyAgent, MyTask>
{
  // ...
}
```

There can be different agent types in a system, in which case they must all inherit from the same base type. This type should then be used as `TAgent`.

#### 4a. Functional Behaviour
Subclasses of `BaseAgent` must implement the `void ApplyCapability(ICapability)` method, realizing the system's functional behaviour. The entire resource transfer is implemented in `SafetySharp.Odp`, the resource is available in `BaseAgent.Resource`. The application of a *Produce* capability must set this property to the new resource, the application of a *Consume* capability must set it to `null`.

#### 4b. (Re-) Configuration
Agents must implement the following non-functional property:
```csharp
public IEnumerable<ICapability> AvailableCapabilities { get; }
```
These capabilities can be static (e.g. always returning the same array) or dynamic (e.g. returning a list which is modified during execution).

Additionally, each agent's `ReconfigurationStrategy` property must be initialized (see [ODP: Configuration](../Modelling-Systems-Based-on-ODP:-Configuration)).

### 5. Model
As with all S\# models, there must be a class inheriting from `ModelBase` which integrates the different system components. Each agent's `Update()` method must be called in each system step, either manually or by including the agents as root components.
