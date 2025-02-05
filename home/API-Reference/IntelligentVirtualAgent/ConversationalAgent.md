### ConversationalAgent Class

The `ConversationalAgent` class extends the `AgentBase` class to create an intelligent virtual agent capable of engaging in conversations using various language models and vision capabilities. It manages the interaction loop, speech-to-text, text-to-speech, and querying language models.

### Properties
- `_interactionLoop` (Coroutine): The coroutine managing the interaction loop.
- `_conversation` (List<ChatMessage>): The conversation history, which can include GPTMessage or GeminiMessage.
- `llmQueryResponse` (string): The response from the language model query.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `StartSimpleChat()`             | Starts the interaction loop as a coroutine.      |
| `StopSimpleChat()`              | Stops the interaction loop.                     |
| `InteractionLoop()`             | Coroutine that handles the interaction loop, including STT, querying language models, and TTS. |
| `InitializeConversation()`      | Initializes the conversation history based on the selected foundation model. |
| `QueryLLM_Text(string userMessage)` | Sends a text message to the language model and processes the response. |
| `QueryVLM_Image(string userMessage)` | Sends an image-based request to the visual language model and processes the response. |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `ConversationalAgentEditor`    | Custom editor for the `ConversationalAgent` class, providing buttons for starting and stopping the simple chat. |

### Enums

| Enum                            | Description                                      |
|---------------------------------|--------------------------------------------------|
| `GPTMessageRoles`               | Enum representing the roles in a GPT conversation (SYSTEM, USER, ASSISTANT). |
| `GeminiMessageRole`             | Enum representing the roles in a Gemini conversation (MODEL). |
