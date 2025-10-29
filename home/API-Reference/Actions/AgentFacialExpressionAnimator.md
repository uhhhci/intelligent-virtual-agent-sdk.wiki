The `AgentFacialExpressionAnimator` class manages the facial expressions of an intelligent virtual agent by controlling the animator component. It initializes available facial animations, triggers animations based on action names, and converts actions into `GPTToolItem` objects for language models.

### Properties
- `avaliableAnimations` (List<AgentFacialAnimation>): A list of available facial animations (from `AgentFacialAnimationTypes`).
- `avaliableDidimoActions` (List<DidimoAgentFacialAnimation>): A list of available Didimo-specific facial actions.

### Methods

| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Initializes the `Animator` component. |
| `PopulateActions()` | Populates the available actions lists by calling the static helper methods. |
| `TriggerActionViaActionName(string actionName)` | Triggers an `AgentFacialAnimation` (e.g., CC4) based on the provided action name. |
| `TriggerDidimoActionViaActionName(string actionName)` | Triggers a `DidimoAgentFacialAnimation` based on the provided action name. |
| `GetEnabledActionsAsGPTToolItems()` | Converts the `avaliableAnimations` list into a list of `GPTToolItem` objects. |
| `GetDetailFacialExpressionFiltered(FacialExpressionFilter actionFilter, Gender gender = Gender.Nonbinary)` | Gets a filtered list of `AgentFacialAnimation` actions as `GPTToolItem` objects based on a filter. |
| `GetEnabledDidimoActionsAsGPTToolItems()` | Converts the `avaliableDidimoActions` list into a list of `GPTToolItem` objects. |
| `GetSimpleActionName()` | Retrieves the names of all `avaliableAnimations` as a list of strings. |
| `GetSimpleFacialExpressionNameFiltered(FacialExpressionFilter actionFilter, Gender gender= Gender.Nonbinary)` | Gets a filtered list of `AgentFacialAnimation` names (strings) based on a filter. |
| `GetSimpleDidimoActionName()` | Retrieves the names of all `avaliableDidimoActions` as a list of strings. |