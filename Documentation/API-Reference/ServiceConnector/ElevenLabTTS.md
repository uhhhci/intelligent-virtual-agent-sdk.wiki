### ElevenLabTTS Class

The `ElevenLabTTS` class handles text-to-speech conversion using the Eleven Labs API. It sends text to the API and plays the generated audio using Unity's `AudioSource`.

### Properties
- `apiKey` (string): The API key for accessing the Eleven Labs services.
- `baseUrl` (string): The base URL for the Eleven Labs text-to-speech API.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Start()`                       | Initializes the API key by retrieving it from the general model helper. |
| `SpeakText(string text, AudioSource audioSource, string voiceId = "PAdxtybNJyovCVY7ooPO")` | Starts a coroutine to send the text to the Eleven Labs API and play the generated audio. |
| `SendTextToSpeechRequest(string text, AudioSource audioSource, string voiceId = "PAdxtybNJyovCVY7ooPO")` | Coroutine that sends a text-to-speech request to the Eleven Labs API and plays the generated audio. |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `ElevenLabsRequest`            | Represents the payload structure for the Eleven Labs API request. |
| `ElevenLabsVoiceSettings`      | Represents the voice settings for the Eleven Labs API request, including stability and similarity boost. |