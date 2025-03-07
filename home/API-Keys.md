# Services API-Keys
For different services this package utilizes, you will need different API keys. On this page, you can read how to obtain them and where to add them in the package for the services to run correctly.
To switch between services, change them in the `ConversationalAgent.cs` script of the agent in Unity.

### Running STT and LLM locally
##### Beware that this is an experimental feature and will perform worse than the basic UHAM-conntected services!
The project supports a version of STT and an LMM that can run locally on your machine. To use these you will need to follow these steps:
1. Make sure you have these packages installed:
- [Whisper](https://github.com/Macoron/whisper.unity)
- [GPT4All](https://github.com/Macoron/gpt4all.unity)
2. Make sure your scene has the BasicServiceTemplate.
3. Rightclick the BasicServiceTemplate Gameobject and create two empty children Gameobjects. Name them "LocalLLM" and "WhisperSST".
4. Add the `LlmManager.cs` and `LocalLLMWrapper.cs` scripts to the LocalLLM object and assign the LocalLLM as the manager in the wrapper.
5. Add the `WhisperManager.cs `and the `WhisperSST.cs` scripts to the WhisperSST object, and assign the Microphone Manager and the Whisper Manager.
6. Download the models and add them to their according folder (more information can be found on the respective GitHub pages: [Whisper](https://github.com/Macoron/whisper.unity) and [GPT4All](https://github.com/Macoron/gpt4all.unity)).


## UHAM

### OpenAI
1. Get an [OpenAI account](https://platform.openai.com/signup) or make sure you can log into your existing account.
2. Login to the Account and set up your [billing information](https://platform.openai.com/settings/organization/billing/overview).
3. In your Profile, go to [User API keys](https://platform.openai.com/settings/profile?tab=api-keys) and create a new secret key.
4. Copy the created API key and save it to your computer (you won't be able to copy or see it again).


### Google Cloud
1. Get a [Google account](https://www.google.com/intl/de/account/about/) or make sure you can log into your existing account.
2. Login to the [Google Cloud console](https://console.cloud.google.com) using your Google account.
3. Go to the [project selector page](https://console.cloud.google.com/projectselector2/home)
4. Create a project for managing the cloud connections for Intelligent Virtual Human SK.
5. Set up a [billing account](https://console.cloud.google.com/billing) and enable billing for the project following the corresponding [documentation](https://cloud.google.com/billing/docs/how-to/modify-project).
6. Enable the [Speech-to-Text API](https://console.cloud.google.com/speech/overview) by following the link or going to the search products and resources bar at the top of the page and type in "speech". Select the Cloud Speech-to-Text API from the list of results and click enable.
7. Go to the [credential manager](https://console.cloud.google.com/apis/credentials) and create a service account by clicking "create credentials" on the top of the page.
8. Go to the "keys" tap of your created service account and add a key using JSON format.
9. Download the created API key to your computer.

## Other

### ElevenLabs
TBA

### AzureSpeech
TBA

### Gemini
TBA