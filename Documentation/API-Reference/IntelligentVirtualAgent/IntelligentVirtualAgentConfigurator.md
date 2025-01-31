### IntelligentVirtualAgentConfigurator Class

The `IntelligentVirtualAgentConfigurator` class is responsible for setting up and managing an intelligent virtual agent in the Unity scene. It handles the instantiation of the agent prefab, assignment of the animator controller, setup of lip sync, and configuration of the audio source.

### Properties
- `agentPrefab` (GameObject): The prefab used to instantiate the agent.
- `animatorController` (RuntimeAnimatorController): The animator controller assigned to the agent.
- `agentInstance` (GameObject): The reference to the instantiated virtual agent.
- `simpleChatBehavior` (SimpleChatBehaviour): The reference to the SimpleChatBehaviour component.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `SetupVirtualAgent()`           | Instantiates the agent prefab, assigns the animator controller, sets up lip sync, and configures the audio source. |
| `SetupAudio()`                  | Sets up the audio source for the agent by assigning it to the SimpleChatBehaviour component. |
| `AssignAnimatorController()`    | Assigns the animator controller to the agent's Animator component. |
| `SetupLipSync()`                | Attaches the Oculus LipSync scripts to the agent and configures the lip sync settings. |
| `DestroyVirtualAgent()`         | Destroys the instantiated agent instance.        |