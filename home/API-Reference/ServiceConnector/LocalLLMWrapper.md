This class manages interactions with a local large language model (LLM) using the [Gpt4All](https://github.com/Macoron/gpt4all.unity) library. It handles sending prompts to the model and maintaining the conversation history.

*Note: The provided file `LocalLLMWrapper.cs` is entirely commented out. This documentation describes the code as if it were active.*

### Properties
- `manager` (LlmManager): Manages the local large language model.
- `_conversationHistory` (StringBuilder): (Private) Stores the conversation history.

### Methods

| Method | Description |
| :--- | :--- |
| `Awake()` | (Private) Initializes the conversation history and sets up the response handler. |
| `SendPrompt(string prompt)` | Sends a prompt to the LLM and returns the model's response. |
| `OnResponseHandler(string response)` | (Private) A callback method that handles response updates, logging the history. |