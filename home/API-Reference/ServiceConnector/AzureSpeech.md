---
title: AzureSpeech (Experimental)
---
### AzureSpeech Class

The `AzureSpeech` class handles text-to-speech conversion using Microsoft's Cognitive Services Speech SDK. It integrates with Unity's `AudioSource` to play the synthesized speech.

### Properties
- `currentAudioSource` (AudioSource): The audio source currently being used to play the synthesized speech.
- `currentVoiceType` (VoiceType): The type of voice to use (CustomVoice or StandardVoice).
- `Region` (string): The Azure service region.
- `fallbackVoiceName` (string): The name of the fallback voice to use if a custom voice is not specified.
- `customVoiceName` (string): The name of the custom voice to use.
- `endpointID` (string): The endpoint ID for the custom voice.
- `SubscriptionKey` (string): The subscription key for Azure Cognitive Services.
- `SampleRate` (const int): The sample rate for the audio (24,000 Hz).
- `lastAudioChunkLength` (float): The length of the last audio chunk.
- `message` (string): The message to display for debugging purposes.
- `threadLocker` (object): An object used for thread synchronization.
- `audioSourceNeedStop` (bool): Indicates whether the audio source needs to be stopped.
- `speechConfig` (SpeechConfig): The configuration for the speech synthesizer.
- `synthesizer` (SpeechSynthesizer): The speech synthesizer.
- `isSpeechCompleted` (bool): Indicates whether the speech synthesis is completed.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Start()`                       | Initializes the Azure Speech SDK and sets up the speech synthesizer. |
| `hasSpeechCompleted()`          | Returns whether the speech synthesis is completed. |
| `Speak(string t, AudioSource audioSource)` | Converts text to speech and plays it using the specified audio source. |
| `Update()`                      | Stops the audio source if needed.                |
| `OnDestroy()`                   | Disposes of the speech synthesizer when the object is destroyed. |