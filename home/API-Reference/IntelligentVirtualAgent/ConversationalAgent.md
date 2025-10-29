The `ConversationalAgent` class extends the `AgentBase` class to create an intelligent virtual agent capable of engaging in conversations using various language models and vision capabilities. It manages the interaction loop, speech-to-text, text-to-speech, and querying language models.

### Properties
- `_interactionLoop` (Coroutine): (Protected) The coroutine managing the interaction loop.
- `_conversation` (List<ChatMessage>): (Protected) The conversation history, which can include `GPTMessage` or `GeminiMessage`.
- `llmQueryResponse` (string): (Protected Private) The response from the language model query.

### Methods

| Method | Description |
| :--- | :--- |
| `StartSimpleChat()` | Starts the interaction loop as a coroutine. |
| `StopSimpleChat()` | Stops the interaction loop. |
| `InteractionLoop()` | (Private) Coroutine that handles the main interaction loop (STT, LLM query, TTS, and actions). |
| `AddToConversation(string responseText)` | (Private) Adds the assistant's response to the `_conversation` history list. |
| `InitializeConversation()` | (Private) Initializes the conversation history with the system prompt based on the selected foundation model. |
| `QueryLLM_Text(string userMessage)` | Asynchronously queries the language model with a text message. |
| `QueryVLM_Image(string userMessage, byte[] imageData)` | Asynchronously queries the visual language model with a text message and image data. |
| `OnGUI()` | (Private) Renders the debug GUI buttons (Start/Stop Chat, Gaze controls) in the editor or standalone build. |
| `StartQuickSpeech(string text)` | Public method to start the `QuickSpeech` coroutine. |
| `QuickSpeech(string text)` | (Private) Coroutine that makes the agent speak a given text with appropriate actions, without a full STT loop. |