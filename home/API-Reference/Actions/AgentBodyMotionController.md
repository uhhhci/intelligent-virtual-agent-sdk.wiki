### AgentBodyMotionController Class

The `AgentBodyMotionController` class manages the body motions of an intelligent virtual agent. It initializes available actions, triggers animations based on action names, and converts actions into GPT tool items.

### Properties
- `avaliableActions` (List<AgentAction>): A list of available actions that the agent can perform.
- `animator` (Animator): The Animator component attached to the agent's avatar.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Start()`                       | Initializes the Animator component and checks if it is attached to the avatar. |
| `PopulateActions()`             | Populates the available actions by retrieving them from the `AgentActions` class. |
| `TriggerActionViaActionName(string actionName)` | Triggers an animation based on the provided action name. |
| `GetEnabledActionsAsGPTToolItems()` | Converts the enabled actions into a list of `GPTToolItem` objects. |
| `GetSimpleActionName()`         | Retrieves the names of the available actions as a list of strings. |