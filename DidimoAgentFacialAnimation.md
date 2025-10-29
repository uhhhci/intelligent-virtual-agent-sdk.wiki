An abstract base class for defining facial animations or expressions. It provides common properties and methods for triggering animations and converting the action to a `GPTToolItem`.

### Properties
- `Name` (string): The name of the animation (e.g., "happy").
- `Description` (string): A brief description of what the animation represents.
- `Categories` (List<string>): A list of categories the animation belongs to.
- `Parameters` (Dictionary<...>): A dictionary defining parameters for the animation (unused in the base class).

### Methods

| Method | Description |
| :--- | :--- |
| `DidimoAgentFacialAnimation(string name, string description, List<string> categories)` | (Protected) Constructor to initialize the base properties. |
| `TriggerSimpleAnimation(Animator animator)` | Sets a trigger on the provided `Animator` using the class's full name. |
| `StoppAnimationTrigger(Animator animator)` | Resets the trigger on the provided `Animator`. |
| `ToGPTToolItem()` | Converts the animation's properties into a `GPTToolItem` format for use with language models. |

---

### DidimoAgentCognitiveState Class (Abstract)

An abstract base class for defining cognitive states. It shares an identical structure to `DidimoAgentFacialAnimation` but is intended for a different category of actions.

### Properties
- `Name` (string): The name of the state.
- `Description` (string): A brief description of the state.
- `Categories` (List<string>): A list of categories the state belongs to.
- `Parameters` (Dictionary<...>): A dictionary defining parameters for the state.

### Methods

| Method | Description |
| :--- | :--- |
| `DidimoAgentCognitiveState(string name, string description, List<string> categories)` | (Protected) Constructor to initialize the base properties. |
| `TriggerSimpleAnimation(Animator animator)` | Sets a trigger on the provided `Animator` using the class's full name. |
| `StoppAnimationTrigger(Animator animator)` | Resets the trigger on the provided `Animator`. |
| `ToGPTToolItem()` | Converts the state's properties into a `GPTToolItem` format. |

---

### Basic Emotion Subclasses

A collection of concrete classes that inherit from `DidimoAgentFacialAnimation` to represent basic emotions.

| Class | Description |
| :--- | :--- |
| `happy` | IVA is happy |
| `sad` | IVA is sad |
| `angry` | IVA is angry |
| `scared` | IVA is scared |
| `disgusted` | IVA is disgusted |
| `surprised` | IVA is surprised |
| `neutral` | IVA is neutral |

---

### DidimoAgentFacialAnimations Class (Static)

A static helper class used to discover all available facial animations.

### Methods

| Method | Description |
| :--- | :--- |
| `GetAvailableActions()` | (Static) Uses reflection to find and instantiate all classes that inherit from `DidimoAgentFacialAnimation`, returning them as a list. |

---

### DidimoAgentCognitiveStates Class (Static)

A static helper class used to discover all available cognitive states.

### Methods

| Method | Description |
| :--- | :--- |
| `GetAvailableActions()` | (Static) Uses reflection to find and instantiate all classes that inherit from `DidimoAgentCognitiveState`, returning them as a list. |