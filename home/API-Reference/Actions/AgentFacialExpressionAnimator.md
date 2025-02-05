### AgentFacialExpressionAnimator Class

The `AgentFacialExpressionAnimator` class manages the facial expressions of an intelligent virtual agent by controlling the animator component. It initializes available facial animations, triggers animations based on action names, and converts actions into GPT tool items.

### Properties
- `avaliableAnimations` (List<AgentFacialAnimation>): A list of available facial animations that the agent can perform.
- `animator` (Animator): The Animator component attached to the agent's avatar.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Start()`                       | Initializes the Animator component and checks if it is attached to the avatar. |
| `PopulateActions()`             | Populates the available actions by retrieving them from the `AgentFacialAnimations` class. |
| `TriggerActionViaActionName(string actionName)` | Triggers an animation based on the provided action name. |
| `GetEnabledActionsAsGPTToolItems()` | Converts the enabled actions into a list of `GPTToolItem` objects. |
| `GetSimpleActionName()`         | Retrieves the names of the available actions as a list of strings. |