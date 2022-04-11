# Description

Custom input event type for a [twist](https://github.com/Federico-Ciuffardi/Godot-Touch-Input-Manager#supported-gestures).

# Properties
| Type                                                                                       | Name     | Description                                                                                                                |
|--------------------------------------------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html#class-vector2) | position | Mean of the positions of the involved fingers in the last frame                                                            |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html)                   | relative | Change in the angle of the involved fingers to the mean of their positions in the current frame compared to the last frame |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html)                       | fingers  | Number of involved fingers                                                                                                 |
