### OllamaWrapper Class

The `OllamaWrapper` class manages interactions with the Ollama API for sending text-based requests and receiving responses. It handles the setup of the HTTP client, sending requests, and processing responses.

### Properties
- `urlType` (URLType): The type of URL to use for the API request (Local_Ollama or UHAM_VLLM).
- `ollamaApiUrl` (string): (Private) The API endpoint for the local Ollama server.
- `vllmUHAMApiUrl` (string): (Private) The API endpoint for the UHAM VLLM server.
- `apiKey` (string): (Private) The API key for authentication (if required).
- `httpClient` (HttpClient): (Private Static) The HTTP client used for making requests to the Ollama API.

### Methods

| Method | Description |
| :--- | :--- |
| `Awake()` | (Private) Initializes the HTTP client. |
| `InitializeHttpClient()` | (Private) Sets up the HTTP client with necessary headers and authentication. |
| `SendTextMessage(List<GPTMessage> messages, string userMessage, FoundationModels modelType, Action onRequest = null, List<GPTToolItem> tools = null, FunctionCallingMode mode = FunctionCallingMode.AUTO)` | Sends a text message to the Ollama API and returns the response. |
| `SendOllamaRequest(List<GPTMessage> messages, FoundationModels modelType)` | (Private) Sends a request to the Ollama API with the specified model. |
| `SendRequest(OllamaRequestPayload payload)` | (Private) Sends the request payload to the appropriate API endpoint and processes the response. |
| `ExtractResponseTextContent(string jsonResponse)` | (Private) Extracts the text content from the Ollama API response. |

### Nested Classes

| Class | Description |
| :--- | :--- |
| `OllamaRequestPayload` | (Private) Represents the payload structure for the Ollama API request. |

### Enums

| Enum | Description |
| :--- | :--- |
| `URLType` | (Public) Enum representing the type of URL to use (Local_Ollama or UHAM_VLLM). |
| `FunctionCallingMode` | (Public) Enum representing the function calling mode (AUTO or NONE). |

### OllamaModelHelper Class

The `OllamaModelHelper` class provides helper methods for retrieving model names based on the `FoundationModels` enum.

### Methods

| Method | Description |
| :--- | :--- |
| `GetModelName(FoundationModels model)` | (Public Static) Returns the model name as a string based on the provided `FoundationModels` enum value. |