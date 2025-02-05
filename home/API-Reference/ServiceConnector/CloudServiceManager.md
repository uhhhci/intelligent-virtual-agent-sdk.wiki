### CloudServiceManager Class

The `CloudServiceManager` class manages connections to various cloud services for speech-to-text, text-to-speech, and language model processing. It integrates with multiple service connectors and provides methods to interact with these services.

### Properties
- `_serviceConnectorManager` (ServiceConnectorManager): Manages the connections to various service connectors.
- `azureSpeech` (AzureSpeech): Manages the Azure Speech service for text-to-speech.
- `elevenLabTTS` (ElevenLabTTS): Manages the Eleven Labs text-to-speech service.
- `openAIWrapper` (OpenAIWrapper): Manages interactions with the OpenAI API.
- `googleCloudWrapper` (GoogleCloudAIWrapper): Manages interactions with the Google Cloud AI Gemini API.
- `localLLM` (LocalLLMWrapper): Manages interactions with a local large language model.
- `whisperSTT` (WhisperSTT): Manages the Whisper speech-to-text service.
- `ollamaWrapper` (OllamaWrapper): Manages interactions with the Ollama API.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Awake()`                       | Initializes the service connectors and finds the necessary components in the scene. |
| `STT(System.Action<string> callback, VoiceRecognitionService STTService)` | Starts a coroutine to perform speech-to-text using the specified service. |
| `TTS(string text, AudioSource audioSource, VoiceService TTSService)` | Starts a coroutine to perform text-to-speech using the specified service. |
| `SendOllamaTextRequest(string userMessage, List<GPTMessage> _conversation, FoundationModels modelType)` | Sends a text message to the Ollama API and returns the response. |
| `SendOpenAITextRequest(string userMessage, List<GPTMessage> _conversation)` | Sends a text message to the OpenAI API and returns the response. |
| `SendOpenAIImageRequest(string userMessage, List<GPTMessage> _conversation, byte[] imageData)` | Sends an image-based request to the OpenAI API and returns the response. |
| `SendGeminiTextRequest(string userMessage, List<GeminiMessage> _conversation)` | Sends a text message to the Google Cloud AI Gemini API and returns the response. |
| `SendGeminiImageRequest(string userMessage, List<GeminiMessage> _conversation, byte[] imageData)` | Sends an image-based request to the Google Cloud AI Gemini API and returns the response. |
| `SendLocalLLMTextRequest(string userMessage)` | Sends a prompt to the local large language model and returns the response. |
| `QueryVLM(string userMessage, List<ChatMessage> _conversation, FoundationModels serviceType, byte[] imageData)` | Queries a visual language model with an image and returns the response. |
| `QueryLLM(string userMessage, List<ChatMessage> _conversation, FoundationModels serviceType)` | Queries a language model and returns the response. |

### Events

| Event                           | Description                                      |
|---------------------------------|--------------------------------------------------|
| `OnResponse`                    | Event triggered when a response is received.     |
| `OnRequest`                     | Event triggered when a request is made.          |