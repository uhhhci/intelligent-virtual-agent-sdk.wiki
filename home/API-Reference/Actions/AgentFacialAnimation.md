An abstract base class for defining facial animations. It provides common properties and methods for triggering animations on an `Animator` and converting the action to a `GPTToolItem`.

### Properties
- `Name` (string): The name of the animation (e.g., "AmusedSmiling").
- `Description` (string): A brief description of what the animation represents.
- `Categories` (List<string>): A list of categories the animation belongs to.
- `Parameters` (Dictionary<...>): A dictionary defining parameters for the animation.

### Methods

| Method | Description |
| :--- | :--- |
| `AgentFacialAnimation(string name, string description, List<string> categories)` | (Protected) Constructor to initialize the base properties. |
| `TriggerSimpleAnimation(Animator animator)` | Sets a trigger on the provided `Animator` using the class's full name. |
| `StoppAnimationTrigger(Animator animator)` | Resets the trigger on the provided `Animator`. (Note: "Stopp" is the spelling used in the code). |
| `ToGPTToolItem()` | Converts the animation's properties into a `GPTToolItem` format for use with language models. |

---

### AgentCognitiveState Class (Abstract)

An abstract base class for defining cognitive states. It shares an identical structure to `AgentFacialAnimation` but is intended for a different category of actions.

### Properties
- `Name` (string): The name of the state.
- `Description` (string): A brief description of the state.
- `Categories` (List<string>): A list of categories the state belongs to.
- `Parameters` (Dictionary<...>): A dictionary defining parameters for the state.

### Methods

| Method | Description |
| :--- | :--- |
| `AgentCognitiveState(string name, string description, List<string> categories)` | (Protected) Constructor to initialize the base properties. |
| `TriggerSimpleAnimation(Animator animator)` | Sets a trigger on the provided `Animator` using the class's full name. |
| `StoppAnimationTrigger(Animator animator)` | Resets the trigger on the provided `Animator`. (Note: "Stopp" is the spelling used in the code). |
| `ToGPTToolItem()` | Converts the state's properties into a `GPTToolItem` format. |

---

### AgentFacialAnimation Subclasses

These are concrete implementations of `AgentFacialAnimation`, each representing a specific expression. (Note: Commented-out classes from the file are omitted.)

#### Positive Animations
| Class | Description |
| :--- | :--- |
| `AmusedSmiling` | An IVA expressing amusement with a cheerful smile... |
| `ConfidentAndSmile` | An IVA expressing confidence with a warm smile... |
| `EnergeticSmile` | An IVA smiling broadly and showing lively body language... |
| `GladSmiling` | An IVA smiling warmly, conveying happiness and contentment. |
| `Satisfied` | An IVA smiling softly with a contented posture... |
| `TouchingSmile` | An IVA smiling softly with a touched facial expression... |
| `ShowingCompassionExpression` | An IVA expressing compassion with a soft gaze... |
| `ShowingDisbeliefPositiveWay` | An IVA expressing positive disbelief... |
| `SlightlyShyLowerHead` | An IVA lowering their head slightly and smiling shyly... |
| `NodSurely` | An IVA nodding firmly, conveying certainty or agreement. |

#### Negative Animations
| Class | Description |
| :--- | :--- |
| `Disagree` | An IVA shaking their head slightly... |
| `Disgust` | An IVA wrinkling their nose and curling their lip... |
| `Dislike` | An IVA shaking their head and frowning slightly... |
| `Frightened` | An IVA widening their eyes and stepping back slightly... |
| `GrievedLowerHead` | An IVA lowering their head and showing a sorrowful expression... |
| `HelplesslySighed` | An IVA sighing with a slight shrug... |
| `AngryStare` | An IVA expressing anger with a stern stare... |
| `Annoyed` | An IVA expressing annoyance with a slight frown... |
| `ScaredDisturbed` | An IVA backing away slightly with widened eyes... |
| `Resentful` | An IVA frowning slightly with a tense posture... |
| `Irritated` | An IVA furrowing their brow and tapping their foot... |
| `Contempt` | An IVA expressing contempt with a curled lip... |

#### Neutral & Surprise Animations
| Class | Description |
| :--- | :--- |
| `Bewildered` | An IVA expressing bewilderment by raising both eyebrows... |
| `ConfusedUnhappy` | An IVA expressing confusion with a furrowed brow... |
| `Daydream` | An IVA staring off into the distance... |
| `Disbelief` | An IVA raising an eyebrow and leaning slightly backward... |
| `Explore` | An IVA looking around curiously... |
| `Incredulous` | An IVA widening their eyes and raising their brows... |
| `InterestedHeadTilt` | An IVA tilting their head slightly... |
| `SmirkAndRaiseEyeBrow` | An IVA smirking and raising one eyebrow... |
| `HeadTiltForward` | An IVA tilting their head forward slightly... |

---

### AgentFacialAnimations Class (Static)

A static helper class used to discover all available facial animations.

### Methods
| Method | Description |
| :--- | :--- |
| `GetAvailableActions()` | (Static) Uses reflection to find and instantiate all classes that inherit from `AgentFacialAnimation`, returning them as a list. |

---

### AgentCognitiveStates Class (Static)

A static helper class used to discover all available cognitive states.

### Methods
| Method | Description |
| :--- | :--- |
| `GetAvailableActions()` | (Static) Uses reflection to find and instantiate all classes that inherit from `AgentCognitiveState`. (Note: No concrete subclasses are defined in this file, so this will return an empty list). |