---
title: OpenAIWrapper (Experimental)
---
### OpenAIWrapper Class

The `OpenAIWrapper` class manages interactions with the OpenAI API for both text and image-based requests. It handles sending prompts to the OpenAI API, processing responses, and managing conversation history.

### Properties
- `openAIKey` (string): The API key for accessing OpenAI services.
- `model` (GPTModels): The GPT model to use for generating responses.
- `maxTokens` (int): The maximum number of tokens for the response.
- `samplingTemperature` (float): The sampling temperature for the response generation.
- `imageDetail` (ImageDetail): The detail level for image understanding.
- `basePrompt` (string): The base prompt for image understanding requests.
- `httpClient` (HttpClient): The HTTP client used for making requests to the OpenAI API.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Awake()`                       | Initializes the HTTP client and retrieves the OpenAI API key. |
| `InitializeHttpClient()`        | Initializes the HTTP client if it is not already initialized. |
| `TruncateHistory(List<GPTMessage> conversation)` | Truncates the conversation history to fit within the maximum token limit. |
| `SendTextMessage(List<GPTMessage> messages, string userMessage, Action onRequest = null, List<GPTToolItem> tools = null, FunctionCallingMode mode = FunctionCallingMode.AUTO)` | Sends a text message to the OpenAI API and returns the response. |
| `MakeImageRequest(List<GPTMessage> messages, string base64Image, Action onRequest = null, string prompt = "", List<GPTToolItem> tools = null, FunctionCallingMode mode = FunctionCallingMode.AUTO)` | Sends an image-based request to the OpenAI API and returns the response. |
| `SendGPTRequest(List<GPTMessage> messages, List<GPTToolItem> tools, FunctionCallingMode mode)` | Sends a GPT request to the OpenAI API and returns the response. |
| `SendRequest(GPTRequestPayload payload, List<GPTMessage> messages)` | Sends a request to the OpenAI API and processes the response. |
| `ExtractResponseTextContent(string jsonResponse)` | Extracts the text content from the OpenAI API response. |
| `ExtractResponseFunctionContent(string jsonResponse)` | Extracts the function call details from the OpenAI API response. |