# Description

Custom input event type for a [multiple finger drag](https://github.com/Federico-Ciuffardi/Godot-Touch-Input-Manager#supported-gestures).

# Properties
| Type                                                                         | Name     | Description                                                                                                                                        |
|------------------------------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | position | Mean of the positions of the involved fingers in the last frame                                                                                    |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | relative | Mean of the positions of the involved fingers in the current frame relative to the mean of the positions of the involved fingers in the last frame |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html)         | fingers  | Number of involved fingers                                                                                                                         |

