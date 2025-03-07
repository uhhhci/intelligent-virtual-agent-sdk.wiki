---
title: OllamaWrapper (Experimental)
---
### OllamaWrapper Class

The `OllamaWrapper` class manages interactions with the Ollama API for sending text-based requests and receiving responses. It handles the setup of the HTTP client, sending requests, and processing responses.

### Properties
- `urlType` (URLType): The type of URL to use for the API request (Local_Ollama or UHAM_VLLM).
- `ollamaApiUrl` (string): The API endpoint for the local Ollama server.
- `vllmUHAMApiUrl` (string): The API endpoint for the UHAM VLLM server.
- `apiKey` (string): The API key for authentication (if required).
- `httpClient` (HttpClient): The HTTP client used for making requests to the Ollama API.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Awake()`                       | Initializes the HTTP client.                     |
| `InitializeHttpClient()`        | Sets up the HTTP client with necessary headers and authentication. |
| `SendTextMessage(List<GPTMessage> messages, string userMessage, FoundationModels modelType, Action onRequest = null, List<GPTToolItem> tools = null, FunctionCallingMode mode = FunctionCallingMode.AUTO)` | Sends a text message to the Ollama API and returns the response. |
| `SendOllamaRequest(List<GPTMessage> messages, FoundationModels modelType)` | Sends a request to the Ollama API with the specified model. |
| `SendRequest(OllamaRequestPayload payload)` | Sends the request payload to the appropriate API endpoint and processes the response. |
| `ExtractResponseTextContent(string jsonResponse)` | Extracts the text content from the Ollama API response. |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `OllamaRequestPayload`         | Represents the payload structure for the Ollama API request. |
| `FunctionCallingMode`          | Enum representing the function calling mode (AUTO or NONE). |

### Enums

| Enum                            | Description                                      |
|---------------------------------|--------------------------------------------------|
| `URLType`                       | Enum representing the type of URL to use (Local_Ollama or UHAM_VLLM). |
| `FoundationModels`              | Enum representing the different foundation models available for Ollama. |

### OllamaModelHelper Class

The `OllamaModelHelper` class provides helper methods for retrieving model names based on the `FoundationModels` enum.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `GetModelName(FoundationModels model)` | Returns the model name as a string based on the provided `FoundationModels` enum value. |