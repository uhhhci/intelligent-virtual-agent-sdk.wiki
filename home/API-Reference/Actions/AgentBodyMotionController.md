The `AgentBodyMotionController` class manages the body motions of an intelligent virtual agent. It initializes available actions, triggers animations based on action names, and converts actions into `GPTToolItem` objects.

### Properties
- `avaliableActions` (List<AgentAction>): A list of available actions that the agent can perform.
- `animator` (Animator): (Private) The Animator component attached to the agent's avatar.

### Methods

| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Initializes the Animator component and checks if it is attached to the avatar. |
| `PopulateActions()` | Populates the available actions by retrieving them from the `AgentActions` class. |
| `TriggerActionViaActionName(string actionName)` | Triggers an animation based on the provided action name. |
| `GetEnabledActionsAsGPTToolItems()` | Converts the enabled actions into a list of `GPTToolItem` objects. |
| `GetDetailActionsFiltered(BodyActionFilter actionFilter, Gender gender = Gender.Nonbinary)` | Returns a list of `GPTToolItem` objects, filtered by `BodyActionFilter` and `Gender`. |
| `GetSimpleActionName()` | Retrieves the names of all available actions as a list of strings. |
| `GetSimpleActionNameFiltered(BodyActionFilter actionFilter, Gender gender = Gender.Nonbinary)` | Returns a list of action names (strings), filtered by `BodyActionFilter` and `Gender`. |
| `triggerChangeWeight()` | A low-level reactive action that sets the "changeWeight" trigger on the animator. |