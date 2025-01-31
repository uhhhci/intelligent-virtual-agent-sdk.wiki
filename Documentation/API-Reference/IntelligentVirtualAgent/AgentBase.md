### AgentBase Class

The `AgentBase` class serves as a base class for creating intelligent virtual agents. It manages the agent's attributes, interactions, vision, and integration with various cloud services for speech and action recognition.

### Properties
- `agentPrefab` (GameObject): The prefab used to instantiate the agent.
- `characterType` (CharacterType): The type of character (e.g., DIDIMO, CC4).
- `animatorController` (RuntimeAnimatorController): The animator controller for the agent.
- `agentName` (string): The name of the agent.
- `age` (int): The age of the agent.
- `gender` (Gender): The gender of the agent.
- `occupation` (string): The occupation of the agent.
- `additionalDescription` (string): Additional description about the agent.
- `TTSService` (VoiceService): The text-to-speech service used by the agent.
- `foundationModel` (FoundationModels): The foundation model used by the agent.
- `STTService` (VoiceRecognitionService): The speech-to-text service used by the agent.
- `cloudServiceManager` (CloudServiceManager): Manages connections to various cloud services.
- `systemPrompt` (string): The system prompt used for the agent's responses.
- `vision` (bool): Indicates whether the agent has vision capabilities.
- `targetCameraType` (TargetCameraType): The type of camera used for the agent's vision.
- `imageTriggerMode` (ImageTriggerMode): The mode for triggering image capture.
- `resolution` (ImageResolution): The resolution of the captured images.
- `triggerPhrase` (string): The phrase that triggers the agent's vision.
- `agentVisionCamera` (Camera): The camera used for the agent's vision.
- `egoImageData` (byte[]): The image data captured from the agent's perspective.
- `egoDepthData` (byte[]): The depth data captured from the agent's perspective.
- `physicsBasedAnimation` (bool): Indicates whether the agent uses physics-based animations.
- `actionRecognition` (bool): Indicates whether the agent has action recognition capabilities.
- `descriptionMode` (ToolDescriptionMode): The mode for describing the agent's actions.
- `agentAudioSource` (AudioSource): The audio source used by the agent.
- `actionController` (AgentBodyMotionController): Controls the agent's body motions.
- `faceAnimator` (AgentFacialExpressionAnimator): Controls the agent's facial expressions.
- `emotionState` (EmotionalState): The current emotional state of the agent.
- `Mood` (string): The mood of the agent.
- `agentInstance` (GameObject): The instance of the agent in the scene.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Awake()`                       | Initializes the cloud service manager and sets up the system prompt. |
| `Speak(string text)`            | Starts a coroutine to perform text-to-speech using the specified service. |
| `Listen()`                      | Starts a coroutine to perform speech-to-text using the specified service. |
| `ExpressEmotion(string emotion)`| Triggers a facial expression based on the specified emotion. |
| `PerformAction(string action)`  | Triggers a body motion based on the specified action. |
| `CaptureEgocentricImage(Vector2Int res)` | Captures an image from the agent's perspective. |
| `CaptureDepth(Vector2Int res)`  | Captures depth data from the agent's perspective. |
| `SetupVirtualAgent()`           | Sets up the virtual agent by instantiating the prefab and configuring components. |
| `DestroyVirtualAgent()`         | Destroys the virtual agent instance. |
| `AssignAnimatorController()`    | Assigns the animator controller to the agent.    |
| `SetupLipSyncCC4()`             | Sets up lip sync for CC4 characters.             |
| `SetupLipSyncDidimo()`          | Sets up lip sync for Didimo characters.          |
| `SetupAgentVisionCamera(string eyeName)` | Sets up the vision camera for the agent.       |
| `SetupAudio()`                  | Sets up the audio source for the agent.          |
| `SetupAgentActionControllerCC4()` | Sets up the action controller for CC4 characters. |
| `SetupAgentActionControllerDidimo()` | Sets up the action controller for Didimo characters. |
| `FindChildByName(GameObject parent, string childName)` | Finds a child GameObject by name. |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `AgentBaseEditor`              | Custom editor for the `AgentBase` class, providing buttons for setting up and clearing the agent. |
