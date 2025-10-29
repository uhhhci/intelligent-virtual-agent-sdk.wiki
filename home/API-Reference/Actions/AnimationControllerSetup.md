The `AnimationControllerSetup` class is a Unity Editor window utility. It is designed to batch-add a list of `AnimationClips` to a specified layer in an `AnimatorController`. It automatically creates states for each clip, adds corresponding trigger parameters, and sets up transitions from a specified "idle" state to the new animation states and back.

*Note: This class is wrapped in `#if UNITY_EDITOR` and is intended for editor use only.*

### Properties
- `animatorController` (AnimatorController): (Private) The target `AnimatorController` asset to be modified.
- `animationClips` (List<AnimationClip>): (Private) The list of animation clips to be added to the controller.
- `layerName` (string): (Private) The name of the `AnimatorControllerLayer` to add the states to.
- `targetStateName` (string): (Private) The name of the state (e.g., "StandingIdle") from which new animation transitions will originate.

### Static Methods

| Method | Description |
| :--- | :--- |
| `ShowWindow()` | (Public) Opens the "Animation Controller Setup" editor window. Accessible via the Unity menu "Tools/Animation Controller Setup". |

### Methods

| Method | Description |
| :--- | :--- |
| `OnGUI()` | (Private) Renders the user interface for the editor window. |
| `AddAnimationsToController()` | (Private) The core logic triggered by the "Add Animations" button. Processes the clips and modifies the controller. |
| `GetTriggerName(string originalName)` | (Private) A helper method to create a clean trigger parameter name from the original clip name. |
| `GetOrCreateLayer(string layerName)` | (Private) Finds a layer by name in the controller or creates a new one if it doesn't exist. |
| `GetOrCreateIdleState(AnimatorControllerLayer layer)` | (Private) Finds the state specified by `targetStateName` within the layer or creates a new "Idle" state if not found. |
| `HasParameter(AnimatorController controller, string parameterName)` | (Private) A helper check to see if a trigger parameter with the given name already exists. |