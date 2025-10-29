The `AvatarPlaybackCommand` struct is a data container used to synchronize an avatar's state and actions, particularly in a multiplayer or networked environment. It packages the ID of a generated audio clip with the names of action and emotion functions to be triggered.

### Properties
- `audioId` (string): The unique identifier (e.g., UUID) for the audio clip to be played.
- `actionFunction` (string): The name of the action function (e.g., animation) to be executed.
- `emotionFunction` (string): The name of the emotion function (e.g., facial expression) to be set.

### Methods

| Method | Description |
| :--- | :--- |
| `AvatarPlaybackCommand(string audioId, string actionFunction, string emotionFunction)` | Constructor for the struct. Initializes all fields. |