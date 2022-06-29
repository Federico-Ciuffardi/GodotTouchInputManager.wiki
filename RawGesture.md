# Description

This is a custom input event that stores the raw state of a gesture, it can be useful if you want to do something that isn't possible with the other custom input events. A RawGesture is included as a property in all the non [emulated](#gesture-emulation) gestures.
It will also be [fed up](https://docs.godotengine.org/en/stable/classes/class_input.html#class-input-method-parse-input-event) to the Godot built in Input Event system when screen interactions (drag or touch) occur.

## Inner classes

### Event 

| Type                                                                     | Name  | Description        |
|--------------------------------------------------------------------------|-------|--------------------|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html)     | index | Finger index       |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | time  | Time of occurrence |

### Touch (Extends Event) 

| Type                                                                         | Name     | Description                                                                     |
|------------------------------------------------------------------------------|----------|---------------------------------------------------------------------------------|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | position | Position of the involved finger                                                 |
| [boolean](https://docs.godotengine.org/en/stable/classes/class_bool.html)    | pressed  | If it is `true`, the touch is beginning. If it is `false`, the touch is ending. |

### Drag (Extends Event) 

| Type                                                                         | Name     | Description                                                                                                    |
|------------------------------------------------------------------------------|----------|----------------------------------------------------------------------------------------------------------------|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | position | Position of the involved finger at the beginning of the swipe                                                  |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | relative | Position of the involved finger at the end of the swipe relative to its position at the beginning of the swipe |

## Properties

| Type                                                                               | Name           | Description                                                              |
|------------------------------------------------------------------------------------|----------------|--------------------------------------------------------------------------|
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | presses        | {Finger index : last [touch](#touch-extends-event) (pressed)}            |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | releases       | {Finger index : last [touch](#touch-extends-event) (released)}           |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | drags          | {Finger index : the last [drag](#drag-extends-event) of the last touch}  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html)               | active_touches | Number of fingers currently on the screen                                |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html)           | start_time     | Time when the `active_touches` went from 0 to 1                          |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html)           | elapsed_time   | Time elapsed from the `start_time`                                       |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | history        | {Finger index : {property_name : [events (latest at the end)] } }        |

## Methods

| Method                                                                                                                                                                         | Description                                                                                                                                         |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| size() -> [int](https://docs.godotengine.org/en/stable/classes/class_int.html)                                                                                                 | Returns the maximum number of fingers on the screen since the gesture started                                                                       |
| rollback_relative(time : [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) -> [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | Returns an array containing at index 0 the RawGesture state `time` seconds ago, and at index 1 the events that occurred in that last `time` seconds |
| rollback_absolute(time : [float](https://docs.godotengine.org/en/stable/classes/class_float.html)) -> [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | Returns an array containing at index 0 the RawGesture state at `time`, and at index 1 the events between that `time` and now.                       |

