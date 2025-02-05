---
title: '  '
---


## MicrophoneManager
This class manages the microphone selection and GUI. It is used by the Speech-To-Text services.

### Properties
- `SelectedMicrophoneDevice` (string): The currently selected microphone device.
- `SelectedMicrophone` (bool): Indicates whether a microphone has been selected.
- `AutoselectMicrophone` (bool): Automatically selects the first available microphone on mobile devices.

### Methods

| Method          | Description                     |
|-----------------|---------------------------------|
| `SelectMicrophone(string device)` | Selects a specific microphone device.             |
| `StopAllRecordings()` | Stops all ongoing microphone recordings. |
| `IsRecording` | Checks if any microphone is currently recording. |
| `Start()` | Initializes the selected microphone if auto-selection is enabled. |
| `OnGUI()` | Displays a GUI for selecting a microphone and shows recording status. |