The `SimpleChatBehaviour` class manages a basic interaction loop for an intelligent virtual agent, including speech-to-text (STT), processing user input with a language model, and text-to-speech (TTS). It handles the conversation flow and integrates with various service connectors.

### Properties
- `agentAudioSource` (AudioSource): The audio source used by the agent to play TTS audio.
- `contextMessage` (string): The initial context message for the conversation.
- `userMessage` (string): The initial user message.
- `agentMessage` (string): The initial agent message.
- `interactionUserMessage` (string): A sample user message for interaction.
- `_serviceConnectorManager` (ServiceConnectorManager): (Private) Manages the connections to various service connectors.
- `_model` (LanguageModelConnection.GPT_Models): (Private) The GPT model used for generating responses.
- `_conversation` (List<GPTMessage>): (Private) The conversation history.
- `_interactionLoop` (Coroutine): (Private) The coroutine managing the interaction loop.

### Methods

| Method | Description |
| :--- | :--- |
| `Awake()` | (Private) Initializes the service connector manager. |
| `InitializeConversation()` | (Private) Initializes the conversation history with initial messages. |
| `StartSimpleChat()` | Starts the interaction loop as a coroutine. |
| `StopSimpleChat()` | Stops the interaction loop. |
| `SetChatGPTModel(LanguageModelConnection.GPT_Models model)` | Allows the user to set the GPT model used for generating responses. |
| `InteractionLoop()` | (Private) Coroutine that handles the interaction loop, including STT, querying language models, and TTS. |
