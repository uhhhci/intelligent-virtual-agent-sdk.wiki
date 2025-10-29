The `RealisticGazeContingentAgent` class extends `AgentBase` to create a conversational agent that integrates with the **Realistic Eye Movements** asset. It replaces the default gaze behavior with the asset's `EyeAndHeadAnimator` and `LookTargetController` for more lifelike gaze.

*Note: The provided file `RealisticGazeContingentAgent.cs` is entirely commented out. This documentation describes the code as if it were active.*

### Properties
- `_interactionLoop` (Coroutine): (Protected) The coroutine managing the interaction loop.
- `_conversation` (List<ChatMessage>): (Protected) The conversation history.
- `llmQueryResponse` (string): (Protected Private) The response from the language model query.
- `eyeHeadAnimator` (EyeAndHeadAnimator): (Private) Component from the "Realistic Eye Movements" asset to control head and eye weights.
- `lookTargetController` (LookTargetController): (Private) Component from the "Realistic Eye Movements" asset to direct the agent's gaze.

### Methods

| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Finds the VR player and gets the `EyeAndHeadAnimator` and `LookTargetController` components. |
| `Update()` | (Private) Calls `checkAnimationState()` to manage gaze weights during animations. |
| `StartSimpleChat()` | Starts the interaction loop and sets the agent's gaze to look at the player. |
| `StartQuickSpeech(string text)` | Public method to start the `QuickSpeech` coroutine. |
| `QuickSpeech(string text)` | (Private) Coroutine that makes the agent speak a given text with appropriate actions and gaze. |
| `StopSimpleChat()` | Stops the interaction loop and hides UI indicators. |
| `InteractionLoop()` | (Private) The main interaction coroutine (STT, LLM query, TTS, and gaze). |
| `AddToConversation(string responseText)` | (Private) Adds the assistant's response to the `_conversation` history list. |
| `InitializeConversation()` | (Private) Initializes the conversation history with the system prompt. |
| `QueryLLM_Text(string userMessage)` | Asynchronously queries the language model with a text message. |
| `QueryVLM_Image(string userMessage, byte[] imageData)` | Asynchronously queries the visual language model with a text message and image data. |
| `FindVRPlayer()` | (Private) Utility to find the player's head transform (VR or main camera). |
| `OnGUI()` | (Private) Renders the debug GUI buttons (Start/Stop Chat, Gaze controls). |
| `SetupRealisticEyeMovementCC4()` | (Private) Attaches and configures the "Realistic Eye Movements" components for a CC4 character. |
| `SetupVirtualAgent()` | (Override) Overrides `AgentBase.SetupVirtualAgent` to add the `SetupRealisticEyeMovementCC4` call. |
| `createSystemPrompt()` | (Override) Overrides `AgentBase.createSystemPrompt` to add gaze behaviors ("LookAtUser", "LookIdly") to the prompt. |
| `LookAtPlayer()` | Sets the `LookTargetController` to look at the player. |
| `LookAwayIdly()` | Sets the `LookTargetController` to look around idly. |
| `checkAnimationState()` | (Private) Checks the current animation clip to smoothly enable/disable eye/head animation weights. |
| `SmoothDisableEyeHeadAnimation()` | (Private) Coroutine to smoothly fade out the eye/axhead animation weight. |
| `SmoothEnableEyeHeadAnimation()` | (Private) Coroutine to smoothly fade in the eye/head animation weight. |