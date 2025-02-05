---
title: AgentFacialAnimation
---


### AgentFacialAnimation Class

The `AgentFacialAnimation` class defines various facial animations that an intelligent virtual agent can perform. These animations include emotional expressions and cognitive states. Each animation is represented as a subclass of `AgentFacialAnimation`.

### Properties
- `Name` (string): The name of the animation.
- `Description` (string): A description of the animation.
- `Categories` (List<string>): The categories to which the animation belongs.
- `Parameters` (Dictionary<string, (string type, string propertyDescription, string[] enumValues)>): The parameters required for the animation.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `AgentFacialAnimation(string name, string description, List<string> categories)` | Constructor for the `AgentFacialAnimation` class. Initializes the animation with a name, description, and categories. |
| `TriggerSimpleAnimation(Animator animator)` | Triggers the animation associated with the action. |
| `StoppAnimationTrigger(Animator animator)` | Stops the animation trigger associated with the action. |
| `ToGPTToolItem()`               | Converts the animation to a `GPTToolItem` for use with GPT models. |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `Bewildered`                   | Represents a facial animation where the agent expresses bewilderment. |
| `Confused`                     | Represents a facial animation where the agent expresses confusion. |
| `Daydream`                     | Represents a facial animation where the agent appears to be daydreaming. |
| `Disagree`                     | Represents a facial animation where the agent shows disagreement. |
| `Disbelief`                    | Represents a facial animation where the agent shows disbelief. |
| `Disgust`                      | Represents a facial animation where the agent expresses disgust. |
| `Dislike`                      | Represents a facial animation where the agent shows dislike. |
| `Displeased`                   | Represents a facial animation where the agent shows displeasure. |
| `EnergeticSmile`               | Represents a facial animation where the agent smiles energetically. |
| `Explore`                      | Represents a facial animation where the agent looks around curiously. |
| `Frightened`                   | Represents a facial animation where the agent shows fear. |
| `GladSmiling`                  | Represents a facial animation where the agent smiles warmly. |
| `GrievedLowerHead`             | Represents a facial animation where the agent lowers their head in grief. |
| `HeadTiltForward`              | Represents a facial animation where the agent tilts their head forward. |
| `HelplesslySighed`             | Represents a facial animation where the agent sighs helplessly. |
| `Incredulous`                  | Represents a facial animation where the agent shows incredulity. |
| `InterestedHeadTilt`           | Represents a facial animation where the agent tilts their head in interest. |
| `Satisfied`                    | Represents a facial animation where the agent shows satisfaction. |
| `ShowingDisbeliefPositiveWay`  | Represents a facial animation where the agent shows positive disbelief. |
| `SlightlyShyLowerHead`         | Represents a facial animation where the agent lowers their head shyly. |
| `AngryStare`                   | Represents a facial animation where the agent shows anger. |
| `Annoyed`                      | Represents a facial animation where the agent shows annoyance. |
| `LookAroundNervous`            | Represents a facial animation where the agent looks around nervously. |
| `ScaredDisturbed`              | Represents a facial animation where the agent shows fear or disturbance. |
| `Resentful`                    | Represents a facial animation where the agent shows resentment. |
| `Irritated`                    | Represents a facial animation where the agent shows irritation. |
| `Surprised`                    | Represents a facial animation where the agent shows surprise. |
| `SmirkAndRaiseEyeBrow`         | Represents a facial animation where the agent smirks and raises an eyebrow. |
| `Contempt`                     | Represents a facial animation where the agent shows contempt. |
| `NodSurely`                    | Represents a facial animation where the agent nods firmly. |

### Static Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `GetAvailableActions()`         | Uses reflection to get all available `AgentFacialAnimation` subclasses and returns them as a list. |