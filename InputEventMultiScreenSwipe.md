# Description

Custom input event type for a [multiple finger swipe](#supported-gestures).

# Properties
| Type                                                                         | Name     | Description                                                                                                                                                       |
|------------------------------------------------------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | position | Mean of the positions of the involved fingers at the beginning of the swipe                                                                                       |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | relative | Mean of the positions of the involved fingers at the end of the swipe relative to the mean of the positions of the involved fingers at the beginning of the swipe |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html)         | fingers  | Number of involved fingers                                                                                                                                        |

