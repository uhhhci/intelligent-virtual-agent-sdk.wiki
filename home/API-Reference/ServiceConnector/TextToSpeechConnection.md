### TextToSpeechConnection Class

The `TextToSpeechConnection` class handles the conversion of text to speech using a specified voice and communicates with a text-to-speech (TTS) API. It manages the request to the TTS API and plays the generated audio.

### Properties
- `AvailableVoices` (string[]): An array of available voice names for TTS.
- `selectedVoice` (string): The currently selected voice for TTS.
- `textToSpeechPort` (int): The port used for the TTS API connection.
- `_textToSpeechAddress` (string): The address of the TTS API server.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Start()`                       | Initializes the TTS API address using the server IP and port. |
| `GenerateAudioFile(string text, Action<AudioClip> FinishedPlayingAudio_CB = null)` | Starts a coroutine to generate and play the audio for the given text. |
| `GenerateAudioFile_Start(string text, Action<AudioClip> FinishedGeneratingAudio_CB)` | Coroutine that makes a request to the TTS API and plays the generated audio. |