### LanguageModelConnection Class

The `LanguageModelConnection` class manages interactions with a language model via [WebSocket](https://git.informatik.uni-hamburg.de/presence/internal/ivh-sdk/packages/ivh-sdk-core/-/wikis/Documentation/API-Reference/ServiceConnector/WebsocketConnection) for generating responses to user inputs. It handles sending messages to the model, receiving streamed responses, and managing the connection lifecycle.

### Properties
- `websocketService` (WebsocketConnection): Manages the WebSocket connection for communication with the language model.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Start()`                       | Initializes the WebSocket service.               |
| `GetChat_NLPResponseStreamedAsync(GPTMessage[] messages, GPT_Models model, Action<GPTStreamMessage> stream_callback, int max_tokens = 400, float temperature = 0.35f, bool stream = true, string study_id = "")` | Sends a message to the language model and returns the streamed response asynchronously. |
| `GetChat_NLPResponseStreamed(GPTMessage[] input, GPT_Models model, Action<GPTTextMessage> callback, Action<GPTStreamMessage> stream_callback)` | Starts a coroutine to send a message to the language model and receive the streamed response. |
| `GetChatGPTCompletion(GPTMessage[] messages, Action<GPTTextMessage> callback, int max_tokens, float temperature, bool stream = false, Action<GPTStreamMessage> stream_callback = null, string study_id = "")` | Coroutine that handles sending messages to the language model and processing the streamed response. |
| `GenerateUniqueID()`            | Generates a unique ID for the message.           |

### Enums

| Enum                            | Description                                      |
|---------------------------------|--------------------------------------------------|
| `GPT_Models`                    | Enum representing different GPT models (Chat_GPT_35, Chat_GPT_4_NEW, GPT_4o). |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `GPT_Models_String`            | Provides a method to get the model string based on the `GPT_Models` enum. |
| `GPTStreamMessage`             | Represents a streamed message from the language model, including the delta and completion status. |