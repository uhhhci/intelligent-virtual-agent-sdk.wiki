### WebsocketConnection Class

The `WebsocketConnection` class manages the WebSocket connection for sending and receiving audio and chat data. It handles the connection lifecycle, sending audio data, and processing transcription and chat results.

### Properties
- `clientWebSocket` (ClientWebSocket): The WebSocket client used for communication.
- `source` (CancellationTokenSource): The cancellation token source for managing tasks.
- `state` (string): The current state of the WebSocket connection.
- `websocketPort` (int): The port used for the WebSocket connection.
- `_websocketAddress` (string): The address of the WebSocket server.
- `AudioModeSet` (bool): Indicates whether the audio mode is set.
- `lastTranscription` (TranscriptionResult): The last transcription result received.
- `chatListeners` (List<Action<ChatResult>>): Listeners for chat results.
- `transcriptionListeners` (List<Action<TranscriptionResult>>): Listeners for transcription results.
- `ReadyToReceiveAudio` (bool): Indicates whether the WebSocket is ready to receive audio data.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Start()`                       | Initializes the WebSocket connection and connects to the server. |
| `Connect(Action Connected_CB)`  | Connects to the WebSocket server and invokes the callback when connected. |
| `ConnectToWebsocket(Action Connected_CB)` | Establishes the WebSocket connection and starts receiving data. |
| `sendAudioData(ArraySegment<byte> arr)` | Sends audio data to the WebSocket server. |
| `GetL16(AudioClip clip)`        | Converts an AudioClip to L16 PCM format.         |
| `EnableAudioWebsocket(AudioConfiguration config, Action<bool> SpeechRecognitionReady_Callback)` | Enables audio mode on the WebSocket server. |
| `SendChatGPTRequest(Dictionary<string, string> request)` | Sends a chat request to the WebSocket server. |
| `StopSTT_Task()`                | Sends a request to stop speech-to-text processing. |
| `OnApplicationQuit()`           | Disposes of the WebSocket client and cancels tasks when the application quits. |
| `Update()`                      | Updates the state of the WebSocket connection.   |
| `OnGUI()`                       | Displays the transcription result on the GUI (currently disabled). |