This class manages the microphone selection, recording state, and a debug GUI. It is used by Speech-To-Text services.

### Properties
- `SelectedMicrophoneDevice` (string): (Read-Only) The name of the currently selected microphone device.
- `SelectedMicrophone` (bool): (Read-Only) Indicates whether a microphone has been selected.
- `AutoselectMicrophone` (bool): Automatically selects the first available microphone on `Start()`.
- `ShowGUI` (bool): Toggles whether to display the microphone selection and status GUI.
- `userCanTalk` (bool): A flag used by other services to indicate if the microphone is actively listening for user speech.
- `recording` (AudioClip): The `AudioClip` currently being used for recording.
- `IsRecording` (bool): (Read-Only) Checks if any microphone device is currently recording.

### Methods

| Method | Description |
| :--- | :--- |
| `Start()` | (Private) Initializes the selected microphone if `AutoselectMicrophone` is enabled. |
| `StartRecording()` | Starts recording from the `SelectedMicrophoneDevice` into the `recording` AudioClip. |
| `SelectMicrophone(string device)` | Selects a specific microphone device and immediately calls `StartRecording()`. |
| `OnDestroy()` | (Private) Stops the microphone when the object is destroyed. |
| `OnGUI()` | (Private) Displays a GUI for selecting a microphone and shows the recording status. |
| `StopAllRecordings()` | Stops all ongoing microphone recordings on all devices. |