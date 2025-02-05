### AgentStaticExpressionManager Class

The `AgentStaticExpressionManager` class manages the static facial expressions of an intelligent virtual agent by controlling the blendshapes of the character's face. It allows setting predefined facial expressions such as happy, sad, disgust, surprise, angry, and neutral.

### Properties
- `skinnedMeshRenderer` (SkinnedMeshRenderer): The SkinnedMeshRenderer containing the blendshapes for the character's face.
- `transitionDuration` (float): The duration of the transition between facial expressions.

### Methods

| Method                          | Description                                      |
|---------------------------------|--------------------------------------------------|
| `Awake()`                       | Automatically finds the SkinnedMeshRenderer if not assigned. |
| `SetFacialExpression(FacialExpressionType expressionType)` | Sets the facial expression based on the given expression type. |
| `GetExpressionDictionary(FacialExpressionType expressionType)` | Helper method to get the corresponding dictionary for the facial expression. |
| `ApplyFaceExpression(Dictionary<string, float> faceExpression)` | Applies the facial expression based on the dictionary. |

### Nested Classes

| Class                          | Description                                      |
|--------------------------------|--------------------------------------------------|
| `AgentStaticExpressionManagerEditor` | Custom editor for the `AgentStaticExpressionManager` class, providing buttons for setting facial expressions. |

### Enums

| Enum                            | Description                                      |
|---------------------------------|--------------------------------------------------|
| `FacialExpressionType`          | Enum representing different facial expressions (HAPPY, SAD, DISGUST, SURPRISE, ANGRY, NEUTRAL). |

### Predefined Facial Expressions

| Expression                      | Description                                      |
|---------------------------------|--------------------------------------------------|
| `FACE_HAPPY`                    | Dictionary representing the blendshape values for a happy expression. |
| `FACE_SAD`                      | Dictionary representing the blendshape values for a sad expression. |
| `FACE_ANGRY`                    | Dictionary representing the blendshape values for an angry expression. |
| `FACE_DISGUST`                  | Dictionary representing the blendshape values for a disgusted expression. |
| `FACE_FEAR`                     | Dictionary representing the blendshape values for a fearful expression. |
| `FACE_SURPRISE`                 | Dictionary representing the blendshape values for a surprised expression. |
| `FACE_NEUTRAL`                  | Dictionary representing the blendshape values for a neutral expression. |