## Classname
This class manages interactions with a local large language model (LLM) using the [Gpt4All](https://github.com/Macoron/gpt4all.unity) library. It handles sending prompts to the model and maintaining the conversation history.

### Properties
- `manager` (LlmManager): Manages the local large language model.
- `_conversationHistory` (StringBuilder): Stores the conversation history.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Awake()`                       | Initializes the conversation history and sets up the response handler. |
| `SendPrompt(string prompt)`     | Sends a prompt to the LLM and returns the model's response. |
| `OnResponseHandler(string response)` | Handles the response from the LLM and logs the conversation history. |