---
title: AnimationControllerSetup
---

### AnimationControllerSetup Class

The `AnimationControllerSetup` class is an editor window tool for setting up animation clips in an Animator Controller. It allows users to assign an Animator Controller, add animation clips, and configure transitions between states.

### Properties
- `animatorController` (AnimatorController): The Animator Controller to which the animations will be added.
- `animationClips` (List<AnimationClip>): A list of animation clips to be added to the Animator Controller.
- `layerName` (string): The name of the layer in the Animator Controller where the animations will be added.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `ShowWindow()`                  | Displays the Animation Controller Setup editor window. |
| `OnGUI()`                       | Renders the GUI for the editor window, allowing users to assign the Animator Controller, add animation clips, and configure transitions. |
| `AddAnimationsToController()`   | Adds the specified animation clips to the Animator Controller and configures transitions. |
| `GetTriggerName(string originalName)` | Generates a trigger name by modifying the original animation clip name. |
| `GetOrCreateLayer(string layerName)` | Retrieves the specified layer from the Animator Controller or creates it if it doesn't exist. |
| `GetOrCreateIdleState(AnimatorControllerLayer layer)` | Retrieves the "Idle" state from the specified layer or creates it if it doesn't exist. |
| `HasParameter(AnimatorController controller, string parameterName)` | Checks if the specified parameter exists in the Animator Controller. |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `AnimationControllerSetup`     | Custom editor window for setting up animation clips in an Animator Controller. |