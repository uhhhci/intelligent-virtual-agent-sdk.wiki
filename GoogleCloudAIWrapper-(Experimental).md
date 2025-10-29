The `GoogleCloudAIWrapper` class manages interactions with the Google Cloud AI Gemini API for both text and image-based requests. It handles sending prompts to the API, processing responses, and managing the HTTP client.

### Properties
- `geminiAPIKey` (string): (Private) The API key for accessing the Google Cloud AI Gemini services.
- `model` (GeminiModels): The Gemini model to use for generating responses.
- `maxTokens` (int): (Private) The maximum number of tokens for the response.
- `samplingTemperature` (float): The sampling temperature for the response generation.
- `imageDetail` (ImageDetail): The detail level for image understanding.
- `basePrompt` (string): The base prompt for image understanding requests.
- `httpClient` (HttpClient): (Protected Static) The HTTP client used for making requests to the Gemini API.

### Methods

| Method | Description |
| :--- | :--- |
| `InitializeHttpClient()` | (Private) Initializes the HTTP client if it is not already initialized. |
| `Awake()` | (Private) Initializes the HTTP client and retrieves the Gemini API key. |
| `SendTextMessage(List<GeminiMessage> messages, string userMessage, Action onRequest = null, List<GeminiTool> tools = null)` | Sends a text message to the Gemini API and returns the response. |
| `MakeImageRequest(List<GeminiMessage> messages, string base64Image, Action onRequest = null, string prompt = "Caption this image.", List<GeminiTool> tools = null)` | Sends an image-based request to the Gemini API and returns the response. |
| `SendRequest(GeminiRequestPayload payload, List<GeminiMessage> messages)` | (Private) Sends the request payload to the Gemini API and processes the response. |
| `ExtractResponseTextContent(string jsonResponse)` | (Private) Extracts the text content from the Gemini API response. |

### Helper Classes & Enums (Used by this class)

| Class / Enum | Description |
| :--- | :--- |
| `GeminiRequestPayload` | Represents the payload structure for the Gemini API request. |
| `GeminiMessage` | Represents a message sent to or received from the Gemini API. |
| `GeminiMessagePart` | Represents a part of a Gemini message, such as text or inline data. |
| `InlineData` | Represents inline data in a Gemini message, such as an image. |
| `GeminiModels` | Enum representing different Gemini models available. |
| `GeminiMessageRole` | Enum representing the role of a message (USER or MODEL). |
| `ImageDetail` | Enum representing the detail level for image understanding. |