The `CloudServiceManager` class acts as a central hub for managing connections to various cloud and local services, including speech-to-text, text-to-speech, and language model processing. It abstracts the specific implementations of different services (like Azure, Google, OpenAI, Ollama, etc.) into a unified interface.

### Properties
- `ServiceConnectorManager` (ServiceConnectorManager): (Read-Only) A reference to the singleton instance of the `ServiceConnectorManager`.
- `_serviceConnectorManager` (ServiceConnectorManager): (Private) Private field for the `ServiceConnectorManager`.
- `azureSpeech` (AzureSpeech): (Private) Manages the Azure Speech service.
- `elevenLabTTS` (ElevenLabTTS): (Private) Manages the Eleven Labs text-to-speech service.
- `openAIWrapper` (OpenAIWrapper): (Private) Manages interactions with the OpenAI API.
- `googleCloudWrapper` (GoogleCloudAIWrapper): (Private) Manages interactions with the Google Cloud AI Gemini API.
- `whisperSTT` (WhisperSTT): (Private) Manages the local Whisper speech-to-text service.
- `ollamaWrapper` (OllamaWrapper): (Private) Manages interactions with the Ollama API.

### Events

| Event | Description |
| :--- | :--- |
| `OnResponse` | (Protected Static) Event triggered when a response is received. |
| `OnRequest` | (Protected Static) Event triggered when a request is made. |

### Methods

| Method | Description |
| :--- | :--- |
| `Awake()` | (Private) Initializes the service connectors and finds the necessary service components in the scene. |
| `STT(AgentLanguage language, VoiceRecognitionService STTService)` | Asynchronously performs speech-to-text using the specified service and language. Returns a `Task<string>`. |
| `TTSGeneratePlaybackCommand(StructuredOutput structuredOutput, VoiceService TTSService, Action<AvatarPlaybackCommand> callback = null)` | Coroutine for multiplayer. Generates an audio ID from the text and returns an `AvatarPlaybackCommand` via callback without playing audio. |
| `PlayAvatarPlaybackCommand(AvatarPlaybackCommand avatarPlaybackCommand, AudioSource audioSource, Action<string, string> performActionEmotionCallback = null)` | Coroutine for multiplayer. Downloads the audio from the `audioId`, plays it on the `audioSource`, and triggers action/emotion callbacks. |
| `TTS(string text, AudioSource audioSource, VoiceService TTSService, Action<float> latencyMeasurement = null)` | Coroutine that performs text-to-speech using the specified service and plays the result on the `audioSource`. |
| `SendOllamaTextRequest(string userMessage, List<GPTMessage> _conversation, FoundationModels modelType)` | Asynchronously sends a text message to the Ollama API and returns the response as a `Task<string>`. |
| `SendOpenAITextRequest(string userMessage, List<GPTMessage> _conversation)` | Asynchronously sends a text message to the OpenAI API and returns the response as a `Task<string>`. |
| `SendOpenAIImageRequest(string userMessage, List<GPTMessage> _conversation, byte[] imageData)` | Asynchronously sends an image-based request to the OpenAI API and returns the response as a `Task<string>`. |
| `SendGeminiTextRequest(string userMessage, List<GeminiMessage> _conversation, List<GeminiTool> tools=null)` | Asynchronously sends a text message to the Google Cloud Gemini API and returns the response as a `Task<string>`. |
| `SendGeminiImageRequest(string userMessage, List<GeminiMessage> _conversation, byte[] imageData, List<GeminiTool> tools = null)` | Asynchronously sends an image-based request to the Google Cloud Gemini API and returns the response as a `Task<string>`. |
| `QueryVLM(string userMessage, List<ChatMessage> _conversation, FoundationModels serviceType, byte[] imageData, List<GeminiTool> geminiTools = null)` | Asynchronously queries a visual language model (VLM) with text and an image. Returns a `Task<string>`. |
| `QueryLLM(string userMessage, List<ChatMessage> _conversation, FoundationModels serviceType, List<GemiminiTool> geminiTools =null)` | Asynchronously queries a large language model (LLM) with text. Returns a `Task<string>`. |