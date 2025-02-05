---
title: home/API-Reference/Actions/AgentAction
---
### AgentAction Class

The `AgentAction` class defines various actions that an intelligent virtual agent can perform. These actions include greetings, emotional expressions, and conversational gestures. Each action is represented as a subclass of `AgentAction`.

### Properties
- `Name` (string): The name of the action.
- `Description` (string): A description of the action.
- `Categories` (List<string>): The categories to which the action belongs.
- `Parameters` (Dictionary<string, (string type, string propertyDescription, string[] enumValues)>): The parameters required for the action.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `AgentAction(string name, string description, List<string> categories)` | Constructor for the `AgentAction` class. Initializes the action with a name, description, and categories. |
| `TriggerSimpleAnimation(Animator animator)` | Triggers the animation associated with the action. |
| `StoppAnimationTrigger(Animator animator)` | Stops the animation trigger associated with the action. |
| `ToGPTToolItem()`               | Converts the action to a `GPTToolItem` for use with GPT models. |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `GreetWithQuickBow`            | Represents a greeting action where the agent performs a quick bow. |
| `GreetWithRaiseHand`           | Represents a greeting action where the agent raises and waves their hand. |
| `HappyLittleDance`             | Represents an emotional expression where the agent performs a happy little dance. |
| `ExcitedLittleDance`           | Represents an emotional expression where the agent performs an excited little dance. |
| `ExpressRejection`             | Represents an emotional expression where the agent expresses rejection. |
| `ExpressThankfulness`          | Represents an emotional expression where the agent expresses thankfulness. |
| `Clapping`                     | Represents a conversational action where the agent claps their hands. |
| `AskingAQuestion`              | Represents a conversational action where the agent asks a question. |
| `TalkingSomethingFunny`        | Represents a conversational action where the agent talks about something funny. |
| `TellingASecrete`              | Represents a conversational action where the agent tells a secret. |
| `Yelling`                      | Represents a conversational action where the agent yells. |
| `AnnoyedHeadShake`             | Represents a conversational action where the agent shakes their head in annoyance. |
| `ThoughtfulHeadShake`          | Represents a conversational action where the agent shakes their head thoughtfully. |
| `ShakingHeadNo`                | Represents a conversational action where the agent shakes their head to indicate "no". |
| `HeadNodYes`                   | Represents a conversational action where the agent nods their head to indicate "yes". |
| `SarcasticHeadNod`             | Represents a conversational action where the agent nods their head sarcastically. |
| `HardHeadNod`                  | Represents a conversational action where the agent nods their head strongly. |
| `LengthyHeadNod`               | Represents a conversational action where the agent nods their head in a lengthy manner. |
| `ThoughtfulHeadNod`            | Represents a conversational action where the agent nods their head thoughtfully. |

### Static Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `GetAvailableActions()`         | Uses reflection to get all available `AgentAction` subclasses and returns them as a list. |