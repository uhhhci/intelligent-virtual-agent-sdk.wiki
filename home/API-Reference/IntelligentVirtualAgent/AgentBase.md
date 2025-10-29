The `AgentBase` class serves as an abstract base class for creating intelligent virtual agents. It manages the agent's core attributes, prefab instantiation, service connections (STT, TTS, LLM), non-verbal behaviors (animation, facial expression, gaze), and basic vision capabilities.

### Properties
- `agentPrefab` (GameObject): The prefab used to instantiate the agent.
- `cloudServiceManagerPrefab` (GameObject): The prefab for the `CloudServiceManager`.
- `emotionHandlerType` (EmotionHandlerType): The method used for handling emotions (e.g., FACS, CC4_Animation).
- `characterType` (CharacterType): The type of character model (e.g., CC4OrDIDIMO, Rocketbox).
- `animatorController` (RuntimeAnimatorController): The animator controller for the agent's animations.
- `agentName` (string): The name of the agent.
- `age` (int): The age of the agent.
- `gender` (Gender): The gender of the agent.
- `occupation` (string): The occupation of the agent.
- `language` (AgentLanguage): The primary language for the agent's STT and TTS.
- `additionalDescription` (string): Additional context or personality traits for the system prompt.
- `agentHeight` (float): (Protected) The calculated height of the agent.
- `cloudServiceManager` (CloudServiceManager): (Protected) A reference to the instantiated `CloudServiceManager`.
- `TTSService` (VoiceService): The selected Text-to-Speech service.
- `foundationModel` (FoundationModels): The selected foundation model (LLM/VLM).
- `STTService` (VoiceRecognitionService): The selected Speech-to-Text service.
- `systemPrompt` (string): (Protected) The generated system prompt sent to the language model.
- `vision` (bool): Toggles the agent's vision capabilities.
- `targetCameraType` (TargetCameraType): The camera source for vision (AgentCamera or WebCam).
- `imageTriggerMode` (ImageTriggerMode): How vision capture is triggered (Auto or Manual).
- `resolution` (ImageResolution): The resolution for captured images.
- `triggerPhrase` (string): (Protected) A specific phrase to trigger vision capture in manual mode.
- `webCamTexture` (WebCamTexture): (Protected) The texture from the system's webcam.
- `rawImage` (RawImage): The UI element used to display a webcam feed.
- `agentVisionCamera` (Camera): The camera used for the agent's egocentric vision.
- `egoImageData` (byte[]): (Protected) The byte array of the captured egocentric image.
- `egoDepthData` (byte[]): (Protected) The byte array of the captured depth map.
- `webCamImageData` (byte[]): (Protected) The byte array of the captured webcam image.
- `actionRecognition` (bool): Toggles the action recognition feature (placeholder).
- `descriptionMode` (ToolDescriptionMode): The level of detail for tool descriptions sent to the LLM (Simple or Detail).
- `bodyActionFilter` (BodyActionFilter): Filters the available body actions.
- `facialExpressionFilter` (FacialExpressionFilter): Filters the available facial expressions.
- `agentAudioSource` (AudioSource): The agent's audio source for playing TTS.
- `actionController` (AgentBodyMotionController): Manages the agent's body animations.
- `faceAnimator` (AgentFacialExpressionAnimator): Manages the agent's facial animations.
- `emotionHandler` (EmotionHandler): Manages the agent's FACS-based (blendshape) emotions.
- `eyeGazeController` (EyeGazeController): Manages the agent's eye movement and gaze.
- `wakeupMode` (AIWakeupMode): The mode for triggering the agent's listening state (Automatic or Triggerphase).
- `triggerPhrases` (string[]): An array of phrases to wake up the agent in `Triggerphase` mode.
- `triggeredOnce` (bool): (Protected) A flag to check if the agent has been triggered.
- `characterController` (CharacterController): The component used for agent locomotion.
- `agentInstance` (GameObject): (Protected) The instantiated agent prefab.
- `cloudServiceManagerInstance` (GameObject): The instantiated cloud service manager.
- `player` (Transform): The transform of the user/player (e.g., main camera or VR headset).
- `ListeningIndicator` (GameObject): A UI element shown when the agent is listening.
- `ThinkingIndicator` (GameObject): A UI element shown when the agent is processing.
- `SimpleText` (string): Text used for the `QuickSpeech` function.

### Methods

| Method | Description |
| :--- | :--- |
| `Awake()` | (Protected Virtual) Initializes cloud service manager, system prompt, and vision components. |
| `Start()` | Finds the player and assigns it to the eye gaze controller. |
| `getAnimator()` | Returns the agent's `Animator` component. |
| `Speak(string text)` | Coroutine to make the agent speak the given text using the selected `TTSService`. |
| `Listen()` | Asynchronously waits for and returns the result from the selected `STTService`. |
| `ExpressEmotion(string emotion)` | Triggers an emotion or facial expression on the agent. |
| `PerformAction(string action)` | Triggers a body action (animation) on the agent. |
| `createSystemPrompt()` | (Public Virtual) Generates the system prompt string based on agent attributes and available tools. |
| `WalkTowards(Transform target, float stopDistance, float speed)` | Makes the agent walk towards a target transform. |
| `MoveToPosition(Vector3 targetPosition, float speed)` | (Private) Coroutine that handles the movement and animation for walking. |
| `CaptureEgocentricImage(Vector2Int res)` | (Protected) Captures an image from the `agentVisionCamera`. |
| `CaptureWebcamImage()` | (Protected) Coroutine to capture a downscaled image from the `webCamTexture`. |
| `CaptureDepth(Vector2Int res)` | (Protected) Captures a depth map from the `agentVisionCamera`. |
| `getCloudServiceManager()` | Returns the `CloudServiceManager` instance. |
| `getSystemPrompt()` | Returns the current system prompt string. |
| `setSystemPrompt(string prompt)` | Sets the system prompt to a new value. |
| `SetupVirtualAgent()` | Instantiates the agent and cloud service manager prefabs and configures all necessary components. |
| `DestroyVirtualAgent()` | Destroys the instantiated agent and cloud service manager. |
| `AssignCharacterController()` | Adds and configures a `CharacterController` component on the agent. |
| `AssignAnimatorController()` | Assigns the `animatorController` to the agent's `Animator`. |
| `SetupLipSync()` | Attaches and configures the `OVRLipSync` components to the agent. |
| `SetupAgentVisionCamera()` | Creates and configures the `agentVisionCamera` on the agent's head. |
| `SetupUIIndicator()` | Finds and parents the UI indicators (Listening, Thinking) to the agent's head. |
| `SetupAudio()` | Finds the `AudioSource` component on the agent. |
| `SetupEMotionHandler()` | Attaches and configures the `EmotionHandler` component. |
| `SetupAgentActionController()` | Attaches the `AgentBodyMotionController` and `AgentFacialExpressionAnimator`. |
| `SetupSimpleEyeBlink()` | Attaches and configures the `CharacterBlinkBehavior` component. |
| `SetupEyeGazeController()` | Attaches and configures the `EyeGazeController` component. |
| `CalculateCharacterHeight()` | Calculates the agent's height based on its renderer bounds. |
| `GetTotalBounds()` | Gets the total bounding box of all renderers on the agent. |
| `IsTriggerPhrase(string message)` | Checks if a string contains one of the `triggerPhrases`. |
| `FindEyeTransform(GameObject agentInstance)` | (Private) Helper to find the agent's eye transform by name. |
| `FindSkinnedMeshRenderer(GameObject parentObject)` | (Private) Helper to find the primary `SkinnedMeshRenderer` by name. |
| `FindChildWithPartialName(GameObject parentObject, string partialName)` | (Private) Helper to find a child GameObject by a partial name match. |
| `FindChildByName(GameObject parent, string childName)` | (Private) Helper to recursively find a child GameObject by its exact name. |
| `FindPlayer()` | Finds the player's head transform (VR or main camera) for gaze tracking. |
