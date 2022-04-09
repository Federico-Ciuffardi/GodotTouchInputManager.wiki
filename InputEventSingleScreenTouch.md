# Description

Custom input event type for a [single finger touch](https://github.com/Federico-Ciuffardi/Godot-Touch-Input-Manager#supported-gestures).

# Properties
| Type                                                                         | Name      | Description                                                                                                        |
|------------------------------------------------------------------------------|-----------|--------------------------------------------------------------------------------------------------------------------|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | position  | Position of the involved finger                                                                                    |
| [boolean](https://docs.godotengine.org/en/stable/classes/class_bool.html)    | pressed   | If it is `true`, the touch is beginning. If it is `false`, the touch is ending.                                    |
| [boolean](https://docs.godotengine.org/en/stable/classes/class_bool.html)    | cancelled | If it is `true`, the touch has been cancelled by another touch. If it is `false`, the touch is still the only one. |

