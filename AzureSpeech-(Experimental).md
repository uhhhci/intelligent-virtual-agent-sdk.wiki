The `AzureSpeech` class handles text-to-speech conversion using Microsoft's Cognitive Services Speech SDK. It integrates with Unity's `AudioSource` to play the synthesized speech.

### Enums

| Enum | Description |
| :--- | :--- |
| `AzureVoiceType` | (Public) A large enum listing all available Azure voice names across different languages and styles (e.g., `ENUS_Aria_Neutral`, `DEDE_Katja_Neutral`). |
| `VoiceType` | (Public, nested in `AzureSpeech`) The type of voice to use (CustomVoice or StandardVoice). |

### Properties
- `standardVoiceSelection` (AzureVoiceType): The standard (non-custom) voice to use, selected from the `AzureVoiceType` enum.
- `Instance` (AzureSpeech): (Public Static) A static instance of the `AzureSpeech` class.
- `currentVoiceType` (VoiceType): The type of voice to use (CustomVoice or StandardVoice).
- `Region` (string): The Azure service region (e.g., "westeurope").
- `customVoiceName` (string): The name of the custom voice to use.
- `currentAudioSource` (AudioSource): (Private) The audio source currently playing the speech.
- `SubscriptionKey` (string): (Private) The subscription key for Azure Cognitive Services.
- `isSpeechCompleted` (bool): (Private) A flag indicating whether the speech synthesis has finished.

### Methods

| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Initializes the Azure Speech SDK, retrieves keys, and sets up the speech synthesizer. |
| `hasSpeechCompleted()` | Returns `true` if the speech synthesis and playback are completed. |
| `Speak(string t, AudioSource audioSource, Action<float> latencyCallback = null)` | Converts text to speech and plays it using the specified audio source. Provides a callback for latency. |
| `Update()` | (Private) Stops the audio source once `isSpeechCompleted` is flagged. |
| `OnDestroy()` | (Private) Disposes of the speech synthesizer when the object is destroyed. |

### AzureVoiceTypeExtensions Class

A static helper class for `AzureVoiceType`.

| Method | Description |
| :--- | :--- |
| `ToAzureVoiceString(this AzureVoiceType voiceType)` | (Public Static) Converts an `AzureVoiceType` enum value to its corresponding Azure string name (e.g., "en-US-AriaNeural"). |