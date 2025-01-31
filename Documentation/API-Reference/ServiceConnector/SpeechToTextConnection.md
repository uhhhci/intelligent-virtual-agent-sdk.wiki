## SpeechToTextConnection

The `SpeechToTextConnection` class handles the recording of audio using a selected microphone and transcribes the recorded audio using a WebSocket connection (Google Cloud STT). It integrates with the [MicrophoneManager](https://git.informatik.uni-hamburg.de/presence/internal/ivh-sdk/packages/ivh-sdk-core/-/wikis/ServiceConnector/MicrophoneManager) for microphone management and [WebsocketConnection](https://git.informatik.uni-hamburg.de/presence/internal/ivh-sdk/packages/ivh-sdk-core/-/wikis/ServiceConnector/WebsocketConnection) for transcription.

### Properties
- `websocketService` (WebsocketConnection): Manages the WebSocket connection for transcription.
- `microphoneManager` (MicrophoneManager): Manages microphone selection and recording.
- `AutoselectMicrophone` (bool): Automatically selects the first available microphone on mobile devices.
- `recordingHZ` (int): The recording frequency in Hertz.

### Methods

| Method          | Description                     |
|-----------------|---------------------------------|
| `Start()` | Initializes the WebSocket and Microphone managers.             |
| `GetSpeechToText(Action<string> intermediate_result, Action<string> final_result)` | Starts the coroutine to record and transcribe speech. |
| `StartRecordingCoroutine(Action<string> intermediate_result, Action<string> final_result)` | Coroutine that handles recording and transcription. |
| `StopSTT()` | Forces the stop of speech-to-text recording. |
| `StopRecording(string device = null)` | Stops recording for the specified device or all devices. |
| `RecordingHandler(AudioClip _recording, string _microphoneID)` | Coroutine that handles the audio data and sends it to the WebSocket service. |