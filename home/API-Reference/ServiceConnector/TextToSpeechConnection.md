### TextToSpeechConnection Class

The `TextToSpeechConnection` class handles the conversion of text to speech using a specified voice and communicates with a text-to-speech (TTS) API. It manages requesting audio generation, retrieving audio by ID, and handling the resulting `AudioClip`.

### Properties
- `AvailableVoices` (readonly string[]): An array of available voice names for TTS.
- `selectedVoice` (string): The currently selected voice for TTS.
- `textToSpeechPort` (int): The port used for the TTS API connection.
- `_textToSpeechAddress` (string): (Private) The address of the TTS API server.

### Methods

| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Initializes the TTS API address using the server IP and port. |
| `GetAudioWithId(string id, Action<AudioClip> OnAudioClipReceived)` | Starts a coroutine to download a pre-generated audio file using its ID. |
| `DownloadAudioFile(string id, Action<AudioClip> OnAudioClipReceived)` | (Private) Coroutine that downloads the audio file (MP3) from the server. |
| `GetAudioFileID(string text, Action<string> OnUUIDReceived)` | Starts a coroutine to generate an audio clip and retrieve only its unique ID (UUID). |
| `GenerateAduioClipID(string text, Action<string> OnUUIDReceived)` | (Private) Coroutine that makes a request to the TTS API and returns the `X-Audio-UUID` header. |
| `GenerateAudioFile(string text, Action<AudioClip> FinishedPlayingAudio_CB = null, Action<string> audioClipId = null)` | Starts a coroutine to generate and retrieve the `AudioClip` for the given text. |
| `GenerateAudioFile_Start(string text, Action<AudioClip> FinishedGeneratingAudio_CB, Action<string> audioClipID = null)` | (Private) Coroutine that makes a request to the TTS API and returns the generated `AudioClip`. |