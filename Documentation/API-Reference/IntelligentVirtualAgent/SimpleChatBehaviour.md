### SimpleChatBehaviour Class

The `SimpleChatBehaviour` class manages an interaction loop for an intelligent virtual agent, including speech-to-text (STT), processing user input with a language model, and text-to-speech (TTS). It handles the conversation flow and integrates with various service connectors.

### Properties
- `_serviceConnectorManager` (ServiceConnectorManager): Manages the connections to various service connectors.
- `agentAudioSource` (AudioSource): The audio source used by the agent to play TTS audio.
- `_model` (LanguageModelConnection.GPT_Models): The GPT model used for generating responses.
- `contextMessage` (string): The initial context message for the conversation.
- `userMessage` (string): The initial user message.
- `agentMessage` (string): The initial agent message.
- `interactionUserMessage` (string): A sample user message for interaction.
- `_conversation` (List<GPTMessage>): The conversation history.
- `_interactionLoop` (Coroutine): The coroutine managing the interaction loop.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Awake()`                       | Initializes the service connector manager.       |
| `InitializeConversation()`      | Initializes the conversation history with initial messages. |
| `StartSimpleChat()`             | Starts the interaction loop as a coroutine.      |
| `StopSimpleChat()`              | Stops the interaction loop.                     |
| `SetChatGPTModel(LanguageModelConnection.GPT_Models model)` | Allows the user to set the GPT model used for generating responses. |
| `InteractionLoop()`             | Coroutine that handles the interaction loop, including STT, querying language models, and TTS. |
