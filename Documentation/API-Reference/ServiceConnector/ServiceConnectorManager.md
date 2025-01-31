### ServiceConnectorManager

The `ServiceConnectorManager` class is a singleton that manages the connections to various service connector components, including [speech-to-text](https://git.informatik.uni-hamburg.de/presence/internal/ivh-sdk/packages/ivh-sdk-core/-/wikis/Documentation/API-Reference/ServiceConnector/SpeechToTextConnection), [text-to-speech](https://git.informatik.uni-hamburg.de/presence/internal/ivh-sdk/packages/ivh-sdk-core/-/wikis/Documentation/API-Reference/ServiceConnector/TextToSpeechConnection), [language model](https://git.informatik.uni-hamburg.de/presence/internal/ivh-sdk/packages/ivh-sdk-core/-/wikis/Documentation/API-Reference/ServiceConnector/LanguageModelConnection), and [WebSocket](https://git.informatik.uni-hamburg.de/presence/internal/ivh-sdk/packages/ivh-sdk-core/-/wikis/Documentation/API-Reference/ServiceConnector/WebsocketConnection) connections.

### Properties
- `serverIp` (string): The IP address of the server.
- `localKey` (string): The local key used for authentication.
- `SpeechToTextConnection` (SpeechToTextConnection): Manages the speech-to-text connection.
- `LanguageModelConnection` (LanguageModelConnection): Manages the language model connection.
- `TextToSpeechConnection` (TextToSpeechConnection): Manages the text-to-speech connection.
- `Websocket` (WebsocketConnection): Manages the WebSocket connection.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `OnAwakeSingleton()`            | Callback when the singleton awakes, initializes the UnityMainThreadDispatcher and sets up connections. |
| `OnStartSingleton()`            | Callback when the singleton starts.              |
| `OnUpdateSingleton()`           | Callback when the singleton updates.             |
| `OnDestroySingleton()`          | Callback when the singleton is getting destroyed. |
| `ResetConnection()`             | Resets the connection to all service connector services. |
| `SetupConnection()`             | Sets up the connection to all service connector services. |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `OpenAi`                       | (Commented out) Contains methods to manage the OpenAI API key in system environment variables. |