# Description

Custom input event type for a [pinch](https://github.com/Federico-Ciuffardi/Godot-Touch-Input-Manager#supported-gestures).

# Properties
| Type                                                                         | Name     | Description                                                                                                                 |
|------------------------------------------------------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | position | Mean of the positions of the involved fingers in the last frame                                                               |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html)     | distance | Distance of the involved fingers to the mean of their positions in the last frame                                             |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html)     | relative | Change in the distance of the involved fingers to the mean of their positions in the current frame compared to the last frame |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html)         | fingers  | Number of involved fingers                                                                                                    |

