The `EyeGazeController` class manages the eye and head movements of a humanoid character. It supports gaze shifting using both blendshapes for the eyes and Animator IK for the head. It can be set to different modes, such as looking at the player or idling.

### Enums

| Enum | Description |
| :--- | :--- |
| `GazeMode` | (Public) The different states for the gaze controller (e.g., `Idle`, `LookAtPlayer`). |

### Properties
- `characterSkinnedMeshRenderer` (SkinnedMeshRenderer): The mesh renderer that contains the eye blendshapes.
- `playerTarget` (Transform): The transform of the player/user to look at.
- `maxEyeLookAngle` (float): The maximum angle (in degrees) the eyes can move using blendshapes.
- `eyeBlendshapeStrength` (float): The maximum weight (0-100) applied to the blendshapes.
- `eyeGazeSpeed` (float): The interpolation speed for eye movement.
- `headLookWeight` (float): The weight (0-1) of the head IK, determining how much the head follows the target.
- `headGazeSpeed` (float): The interpolation speed for head movement.
- `maxHeadLookAngle` (float): The maximum angle (in degrees) the head can turn.
- `headLookOffset` (Vector3): An offset applied to the head's IK look-at target.
- `currentGazeMode` (GazeMode): The currently active gaze mode.
- `animator` (Animator): (Private) The character's Animator component, required for head IK.

### Methods

| Method | Description |
| :--- | :--- |
| `Awake()` | (Private) Gets the `Animator` component and performs initial checks. |
| `Start()` | (Private) Finds the `SkinnedMeshRenderer` and caches the blendshape indices. |
| `Update()` | (Private) Calculates the `targetGazeDirection` based on the `currentGazeMode`. |
| `LateUpdate()` | (Private) Calls `ApplyGazeToBlendshapes` to update eye blendshapes after animations. |
| `OnAnimatorIK(int layerIndex)` | (Private) Called by the Animator to apply head IK using `SetLookAtWeight` and `SetLookAtPosition`. |
| `GetEyeCenterPosition()` | (Private) A helper method to approximate the center position of the eyes. |
| `ApplyGazeToBlendshapes(Vector3 gazeDirection)` | (Private) Calculates and applies the correct blendshape weights based on the gaze direction. |
| `ResetAllEyeBlendshapes()` | (Private) Sets all eye blendshape weights to 0. |
| `SetBlendshapeWeightIfValid(int index, float weight)` | (Private) A helper to safely set a blendshape weight. |
| `CheckBlendshapeIndices()` | (Private) Validates that all required blendshapes were found on the mesh. |
| `SetGazeModeIdle()` | Public method to switch the `currentGazeMode` to `Idle`. |
| `SetGazeModeLookAtPlayer()` | Public method to switch the `currentGazeMode` to `LookAtPlayer`. |
| `GetFirstValidBlendshapeIndex(SkinnedMeshRenderer renderer, List<string> possibleNames)` | (Private) A helper to find the first matching blendshape index from a list of possible names. |