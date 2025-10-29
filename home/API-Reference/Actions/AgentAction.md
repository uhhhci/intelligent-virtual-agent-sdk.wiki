An abstract base class for defining body animations and actions. It provides common properties and methods for triggering animations on an `Animator` and converting the action to a `GPTToolItem`.

### Properties
- `Name` (string): The name of the action (e.g., "fcheer01").
- `Description` (string): A brief description of what the action represents.
- `Categories` (List<string>): A list of categories the action belongs to (e.g., "Rocketbox", "Female", "Positive").
- `Parameters` (Dictionary<...>): A dictionary defining parameters for the action.

### Methods

| Method | Description |
| :--- | :--- |
| `AgentAction(string name, string description, List<string> categories)` | (Protected) Constructor to initialize the base properties. |
| `TriggerSimpleAnimation(Animator animator)` | Sets a trigger on the provided `Animator` using the class's full name. |
| `StoppAnimationTrigger(Animator animator)` | Resets the trigger on the provided `Animator`. (Note: "Stopp" is the spelling used in the code). |
| `ToGPTToolItem()` | Converts the action's properties into a `GPTToolItem` format for use with language models. |

---

### AgentAction Subclasses (Rocketbox Animations)

These are concrete implementations of `AgentAction`, each representing a specific body animation from the Rocketbox library.

#### Female Animations
| Class | Description |
| :--- | :--- |
| `fcheer01` | An agent performs a cheer gesture, raising both hands in celebration. |
| `flclaphands01` | An agent claps their hands together, showing appreciation or celebration. |
| `fdancingneutral` | An agent performs a neutral dance, moving rhythmically without strong emotion. |
| `fgesticlaugh` | An agent laughs while gesturing, expressing joy and amusement. |
| `fgesticlistenaccept01` | An agent listens and accepts with a nod, showing attentiveness and agreement. |
| `fgesticlistenangry01` | An agent listens with an irritated expression, indicating frustration or disagreement. |
| `fgesticlistendeny01` | An agent listens while shaking their head, indicating denial or disagreement. |
| `fgesticlistennervous01` | An agent listens with a nervous expression, indicating anxiety or uncertainty. |
| `fgesticlistensad01` | An agent listens with a sad expression, indicating disappointment or sorrow. |
| `fgesticshrug01` | An agent shrugs their shoulders, indicating uncertainty or indifference. |
| `fgestictalkangry01` | An agent talks while showing an angry expression, indicating frustration or confrontation. |
| `fgestictalkexcited01` | An agent talks with excitement, showing enthusiasm and energy. |
| `fgesticthoughtful01` | An agent gestures thoughtfully, indicating deep consideration or reflection. |
| `fidleangry01` | An agent stands idle with an angry expression, indicating frustration or irritation. |
| `fidlecough01` | An agent coughs while standing idle. |
| `fidlelookaround01` | An agent looks around while standing idle. |
| `fidlenervous01` | An agent stands idle with a nervous expression. |
| `fidlerollhead01` | An agent rolls their head while standing idle. |
| `fidlescrathhead01` | An agent scratches their head while standing idle, indicating confusion. |
| `fidleyawn01` | An agent yawns while standing idle, indicating tiredness or boredom. |
| `fidle01` | An agent stands idle in a neutral position. |

#### Male Animations
| Class | Description |
| :--- | :--- |
| `mcheer01` | An agent performs a cheer gesture, raising both hands in celebration. |
| `mlclaphands01` | An agent claps their hands together, showing appreciation or celebration. |
| `mdancingneutral` | An agent performs a neutral dance, moving rhythmically without strong emotion. |
| `mgesticlistenaccept01` | An agent listens and accepts with a nod, showing attentiveness and agreement. |
| `mgesticlistenangry01` | An agent listens with an irritated expression, indicating frustration or disagreement. |
| `mgesticlistendeny01` | An agent listens while shaking their head, indicating denial or disagreement. |
| `mgesticlistennervous01` | An agent listens with a nervous expression, indicating anxiety or uncertainty. |
| `mgesticlistensad01` | An agent listens with a sad expression, indicating disappointment or sorrow. |
| `mgesticshrug01` | An agent shrugs their shoulders, indicating uncertainty or indifference. |
| `mgestictalkangry01` | An agent talks while showing an angry expression, indicating frustration or confrontation. |
| `mgestictalkexcited01` | An agent talks with excitement, showing enthusiasm and energy. |
| `midleangry01` | An agent stands idle with an angry expression. |
| `midlecough01` | An agent coughs while standing idle. |
| `midlelookaround01` | An agent looks around while standing idle. |
| `midleshakearms01` | An agent stands idle shaking his arms. |
| `midlewaiting01` | An agent stands idle waiting for something. |
| `midlenervous0s01` | An agent stands idle with a nervous expression. |
| `midlerollhead01` | An agent rolls their head while standing idle. |
| `midlescrathhead01` | An agent scratches their head while standing idle, indicating confusion. |
| `midleyawn01` | An agent yawns while standing idle, indicating tiredness or boredom. |
| `midleneutral01` | An agent stands idle in a neutral position. |

*Note: A large section of Mixamo animations is commented out and disabled in the source file.*

---

### AgentActions Class (Static)

A static helper class used to discover all available agent actions.

### Methods
| Method | Description |
| :--- | :--- |
| `GetAvailableActions()` | (Static) Uses reflection to find and instantiate all classes that inherit from `AgentAction`, returning them as a list. |