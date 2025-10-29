The `ElevenLabTTS` class handles text-to-speech conversion using the Eleven Labs API. It sends text to the API and plays the generated audio using Unity's `AudioSource`.

### Properties
- `voiceType` (ElevenLabsVoiceType): The default Eleven Labs voice to use.
- `customVoiceID` (string): [Serialized] The ID of a custom voice to use if `voiceType` is set to `Custom`.
- `CustomVoiceID` (string): (Read-Only) Public getter for the `customVoiceID`.
- `apiKey` (string): (Private) The API key for accessing the Eleven Labs services.
- `baseUrl` (string): (Private) The base URL for the Eleven Labs text-to-speech API.

### Methods

| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Initializes the API key by retrieving it from the general model helper. |
| `getVoiceId(ElevenLabsVoiceType voiceType)` | (Private) Returns the string ID associated with the selected `voiceType`. |
| `SpeakText(string text, AudioSource audioSource, string voiceId = "...")` | Starts a coroutine to send the text to the Eleven Labs API and play the generated audio. |
| `SendTextToSpeechRequest(string text, AudioSource audioSource, string voiceId = "...")` | Coroutine that sends a text-to-speech request to the Eleven Labs API and plays the generated audio. |

### Nested Classes

| Class | Description |
| :--- | :--- |
| `ElevenLabsRequest` | (Public) Represents the payload structure for the Eleven Labs API request. |
| `ElevenLabsVoiceSettings` | (Public) Represents the voice settings for the Eleven Labs API request, including stability and similarity boost. |