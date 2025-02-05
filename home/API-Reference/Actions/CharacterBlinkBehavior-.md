### CharacterBlinkBehavior Class

The `CharacterBlinkBehavior` class manages the blinking behavior of a character by controlling the blendshapes of the character's eyes. It schedules and animates blinks at random intervals.

### Properties
- `faceRenderer` (SkinnedMeshRenderer): The SkinnedMeshRenderer containing the blendshapes for the character's face.
- `leftEyeBlendShapeName` (string): The name of the blendshape for the left eye blink.
- `rightEyeBlendShapeName` (string): The name of the blendshape for the right eye blink.
- `eyeBlinkLeftIndex` (int): The blendshape index for the left eye blink.
- `eyeBlinkRightIndex` (int): The blendshape index for the right eye blink.
- `minBlinkInterval` (float): The minimum time between blinks in seconds.
- `maxBlinkInterval` (float): The maximum time between blinks in seconds.
- `blinkDuration` (float): The duration of the blink animation in seconds.
- `nextBlinkTime` (float): The time at which the next blink is scheduled.
- `isBlinking` (bool): Indicates whether the character is currently blinking.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Start()`                       | Initializes the blendshape indices and schedules the first blink. |
| `Update()`                      | Checks if it's time to blink and starts the blink coroutine if necessary. |
| `ScheduleNextBlink()`           | Schedules the next blink at a random interval between `minBlinkInterval` and `maxBlinkInterval`. |
| `Blink()`                       | Coroutine that handles the blink animation by closing and opening the eyes. |
| `AnimateBlendshape(float targetValue)` | Coroutine that animates the blendshape to the target value over half the blink duration. |