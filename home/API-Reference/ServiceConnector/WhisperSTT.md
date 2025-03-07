---
title: WhisperSTT  (Experimental)
---
## WhisperSTT
The `WhisperSTT` class handles the recording of audio using a selected microphone and transcribes the recorded audio using the Whisper model (running locally). It integrates with the WhisperManager (from the [Whisper unity package](https://github.com/Macoron/whisper.unity)) for transcription and [MicrophoneManager](https://git.informatik.uni-hamburg.de/presence/internal/ivh-sdk/packages/ivh-sdk-core/-/wikis/ServiceConnector/MicrophoneManager) for microphone management.

### Properties
- `whisperManager` (WhisperManager): Manages the Whisper model lifecycle.
- `microphoneManager` (MicrophoneManager): Manages microphone selection and recording.
- `recordingHZ` (int): The recording frequency in Hertz.
- `recording` (AudioClip): The audio clip used for recording.

### Methods

| Method          | Description                     |
|-----------------|---------------------------------|
| `Start()` | Initializes the Whisper and Microphone managers.             |
| `GetSpeechToText(Action<string> final_result)` | Starts the coroutine to record and transcribe speech. |
| `StartRecordingCoroutine(Action<string> final_result)` | Coroutine that handles recording and transcription. |
| `FilterNonSpeechAnnotations(string transcription)` | Removes non-speech annotations from the transcription. |
| `StopSTT()` | Forces the stop of speech-to-text recording. |
| `StopRecording(string device = null))` | Stops recording for the specified device or all devices. |