The `AgentStaticExpressionManager` class manages the static facial expressions of an intelligent virtual agent by controlling the blendshapes of the character's face. It allows setting predefined facial expressions such as happy, sad, disgust, surprise, angry, and neutral.

### Enums

| Enum | Description |
| :--- | :--- |
| `FacialExpressionType` | (Public) Enum representing different facial expressions (HAPPY, SAD, DISGUST, SURPRISE, ANGRY, NEUTRAL). |

### Properties
- `skinnedMeshRenderer` (SkinnedMeshRenderer): The SkinnedMeshRenderer containing the blendshapes for the character's face.
- `transitionDuration` (float): The duration of the transition between facial expressions.

### Methods

| Method | Description |
| :--- | :--- |
| `Awake()` | (Private) Automatically finds the SkinnedMeshRenderer if not assigned. |
| `SetFacialExpression(FacialExpressionType expressionType)` | Sets the facial expression based on the given expression type. |
| `GetExpressionDictionary(FacialExpressionType expressionType)` | (Private) Helper method to get the corresponding dictionary for the facial expression. |
| `ApplyFaceExpression(Dictionary<string, float> faceExpression)` | (Private) Applies the facial expression based on the dictionary. |

### Nested Classes

| Class | Description |
| :--- | :--- |
| `AgentStaticExpressionManagerEditor` | (Editor-Only) Custom editor for the `AgentStaticExpressionManager` class, providing buttons for setting facial expressions. |

### Predefined Facial Expressions (Static Dictionaries)

| Expression | Description |
| :--- | :--- |
| `FACE_HAPPY` | (Public Static) Dictionary representing the blendshape values for a happy expression. |
| `FACE_SAD` | (Public Static) Dictionary representing the blendshape values for a sad expression. |
| `FACE_ANGRY` | (Public Static) Dictionary representing the blendshape values for an angry expression. |
| `FACE_DISGUST` | (Public Static) Dictionary representing the blendshape values for a disgusted expression. |
| `FACE_FEAR` | (Public Static) Dictionary representing the blendshape values for a fearful expression. |
| `FACE_SURPRISE` | (Public Static) Dictionary representing the blendshape values for a surprised expression. |
| `FACE_NEUTRAL` | (Public Static) Dictionary representing the blendshape values for a neutral expression. |