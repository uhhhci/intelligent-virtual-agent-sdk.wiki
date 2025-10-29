The `CharacterBlinkBehavior` class manages the automatic blinking behavior of a character by controlling eye blendshapes. It schedules and animates blinks at random intervals.

### Properties
- `faceRenderer` (SkinnedMeshRenderer): The SkinnedMeshRenderer containing the blendshapes for the character's face.
- `leftEyeBlendShapeName` (string): The name of the blendshape for the left eye blink.
- `rightEyeBlendShapeName` (string): The name of the blendshape for the right eye blink.
- `minBlinkInterval` (float): The minimum time between blinks in seconds.
- `maxBlinkInterval` (float): The maximum time between blinks in seconds.
- `blinkDuration` (float): The duration of the blink animation in seconds.

### Methods

| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Initializes the blendshape indices and schedules the first blink. |
| `Update()` | (Private) Checks if it's time to blink and starts the blink coroutine if necessary. |
| `ScheduleNextBlink()` | (Private) Schedules the next blink at a random interval. |
| `Blink()` | (Private) Coroutine that handles the blink animation by closing and opening the eyes. |
| `AnimateBlendshape(float targetValue)` | (Private) Coroutine that animates the blendshape to the target value. |