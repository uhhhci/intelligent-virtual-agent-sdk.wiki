### AgentCognitiveState Class

The `AgentCognitiveState` class defines various cognitive states that an intelligent virtual agent can perform. Each cognitive state is represented as a subclass of `AgentCognitiveState`.

### Properties
- `Name` (string): The name of the cognitive state.
- `Description` (string): A description of the cognitive state.
- `Categories` (List<string>): The categories to which the cognitive state belongs.
- `Parameters` (Dictionary<string, (string type, string propertyDescription, string[] enumValues)>): The parameters required for the cognitive state.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `AgentCognitiveState(string name, string description, List<string> categories)` | Constructor for the `AgentCognitiveState` class. Initializes the cognitive state with a name, description, and categories. |
| `TriggerSimpleAnimation(Animator animator)` | Triggers the animation associated with the cognitive state. |
| `StoppAnimationTrigger(Animator animator)` | Stops the animation trigger associated with the cognitive state. |
| `ToGPTToolItem()`               | Converts the cognitive state to a `GPTToolItem` for use with GPT models. |

### Static Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `GetAvailableActions()`         | Uses reflection to get all available `AgentCognitiveState` subclasses and returns them as a list. |