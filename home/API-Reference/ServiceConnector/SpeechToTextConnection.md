## SpeechToTextConnection

The `SpeechToTextConnection` class handles the recording of audio using a selected microphone and transcribes the recorded audio using a WebSocket connection. It integrates with the `MicrophoneManager` for microphone management and `WebsocketConnection` for transcription.

### Delegates

* `TranscriptionDelegate(WebsocketConnection.TranscriptionResult transcriptionResult)`: A delegate for handling the raw transcription result.

### Properties
- `websocketService` (WebsocketConnection): Manages the WebSocket connection for transcription.
- `microphoneManager` (MicrophoneManager): Manages microphone selection and recording.
- `transcriptionDelegate` (TranscriptionDelegate): A public instance of `TranscriptionDelegate` to be assigned for event handling.
- `AutoselectMicrophone` (bool): Automatically selects the first available microphone.
- `recordingHZ` (int): (Private) The recording frequency in Hertz.
- `lastSamplePosition` (int): (Private) The last read sample position from the audio buffer.

### Methods

| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Initializes the WebSocket and Microphone managers. |
| `GetSpeechToText(AgentLanguage language, Action<string> intermediate_result, Action<string> final_result)` | Starts the coroutine to record and transcribe speech in a specific language. |
| `StartRecordingCoroutine(AgentLanguage language, Action<string> intermediate_result, Action<string> final_result)` | Coroutine that handles enabling the WebSocket audio stream and managing transcription callbacks. |
| `RecordingHandler(AudioClip _recording, string _microphoneID)` | (Private) Coroutine that reads new audio data from the microphone and sends it to the WebSocket service. |
| `ConvertFloatTo16Bit(float[] samples)` | (Private) A helper utility to convert float audio samples to a 16-bit PCM byte array. |