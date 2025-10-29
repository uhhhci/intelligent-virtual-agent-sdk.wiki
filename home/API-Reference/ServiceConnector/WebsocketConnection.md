### WebsocketConnection Class

The `WebsocketConnection` class manages the WebSocket connection for sending and receiving audio and chat data. It handles the connection lifecycle, sending audio data, and processing transcription and chat results.

### Public Properties
| Property | Description |
| :--- | :--- |
| `state` (string) | The current state of the WebSocket connection (e.g., "Open", "Closed"). |
| `websocketPort` (int) | The port used for the WebSocket connection. (Default: 8140) |
| `chatListeners` (List<Action<ChatResult>>) | A list of listeners (callbacks) that are invoked when a `ChatResult` is received. |
| `transcriptionListeners` (List<Action<TranscriptionResult>>) | A list of listeners (callbacks) that are invoked when a `TranscriptionResult` is received. |
| `ReadyToReceiveAudio` (bool) | (Read-Only) Indicates whether the WebSocket is connected, open, and has audio mode enabled. |

### Private Fields
| Field | Description |
| :--- | :--- |
| `clientWebSocket` (ClientWebSocket) | The underlying WebSocket client used for communication. |
| `source` (CancellationTokenSource) | The cancellation token source for managing asynchronous tasks. |
| `token` (CancellationToken) | The cancellation token. |
| `_websocketAddress` (string) | The full address of the WebSocket server (e.g., "ws://127.0.0.1:8140"). |
| `AudioModeSet` (bool) | A flag indicating whether the audio mode has been successfully set on the server. |
| `lastTranscription` (TranscriptionResult) | Caches the last transcription result received. |

### Public Methods
| Method | Description |
| :--- | :--- |
| `Connect(Action Connected_CB)` | Public wrapper to connect to the WebSocket server. Invokes the callback when connected. |
| `sendAudioData(ArraySegment<byte> arr)` | Sends a segment of audio data (as bytes) to the WebSocket server. |
| `EnableAudioWebsocket(AudioConfiguration config, Action<bool> SpeechRecognitionReady_Callback)` | Sends a message to the server to enable audio mode with the specified configuration. |
| `SendChatGPTRequest(Dictionary<string, string> request)` | Asynchronously sends a chat request (as a dictionary) to the WebSocket server. |
| `StopSTT_Task()` | Sends a message to the server to stop the speech-to-text processing (disables audio mode). |

### Static Methods
| Method | Description |
| :--- | :--- |
| `GetL16(AudioClip clip)` | (Public) A static helper method that converts a Unity `AudioClip` into a 16-bit PCM byte array (L16 format). |
| `GetUTF8BytesForString(string str)` | (Private) A static helper method to get a UTF-8 byte array segment from a string. |

### Unity Methods
| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Initializes the WebSocket address and calls `ConnectToWebsocket`. |
| `Update()` | (Private) Updates the public `state` string based on the `clientWebSocket.State`. |
| `OnApplicationQuit()` | (Private) Disposes of the WebSocket client and cancels all tasks when the application quits. |
| `OnGUI()` | (Private) Used for debug purposes to display the last transcription (currently commented out). |

### Private Methods
| Method | Description |
| :--- | :--- |
| `ConnectToWebsocket(Action Connected_CB)` | (Private) Establishes the WebSocket connection and starts the `Receiving` task loop. |

### Nested Classes
| Class Name | Access | Key Properties/Methods | Purpose |
| :--- | :--- | :--- | :--- |
| `AudioConfiguration` | Public | `encoding`, `sampleRateHertz`, `languageCode` | Configures audio settings for speech-to-text processing. |
| `WebsocketUTF8Message<T>` | Private | `message`, `contents`, `GetPackage()` | A generic wrapper for serializing and sending WebSocket messages in UTF-8 format. |
| `Alternative` | Public | `words`, `transcript`, `confidence` | Represents a single transcription alternative with text and confidence. |
| `ResultEndTime` | Public | `seconds`, `nanos` | Tracks the end time of a transcription result. |
| `TranscriptionResult` | Public | `alternatives`, `isFinal`, `stability` | Contains the full transcription result, including alternatives and metadata. |
| `ChatResult` | Public | `message_id`, `delta`, `done` | Represents a chat response from a GPT model, including partial (delta) or full text. |