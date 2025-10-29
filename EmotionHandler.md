The `EmotionHandler` class is responsible for applying facial expressions to a `SkinnedMeshRenderer` by setting blendshape weights. It translates emotion strings (like "happy", "sad") into specific ARKit-compatible blendshape combinations based on the specified `CharacterType`.

### Properties
- `skinnedMeshRenderer` (SkinnedMeshRenderer): The target mesh renderer that contains the blendshapes.
- `characterType` (CharacterType): The type of character (e.g., `CC4OrDIDIMO`, `Rocketbox`), which determines which blendshape indices to use.

### Methods

| Method | Description |
| :--- | :--- |
| `HandleEmotion(string emotion, float intensity, string duration)` | The main public method to trigger an emotion. It calls the appropriate private method based on the emotion string. |
| `SetHappinessBlendshapes(float intensity)` | (Private) Sets the blendshapes for the "happy" emotion. |
| `SetSadnessBlendshapes(float intensity)` | (Private) Sets the blendshapes for the "sad" emotion. |
| `SetAngerBlendshapes(float intensity)` | (Private) Sets the blendshapes for the "angry" emotion. |
| `SetDisgustBlendshapes(float intensity)` | (Private) Sets the blendshapes for the "disgusted" emotion. |
| `SetSurpriseBlendshapes(float intensity)` | (Private) Sets the blendshapes for the "surprised" emotion. |
| `SetFearBlendshapes(float intensity)` | (Private) Sets the blendshapes for the "scared" emotion. |
| `ResetBlendShapes()` | (Private) Resets all blendshape weights on the `skinnedMeshRenderer` to 0. |
| `ResetBlendshapesAfterTime(float time)` | (Private) Coroutine that waits for a specified time and then calls `ResetBlendShapes()`. |