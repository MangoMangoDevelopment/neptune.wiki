# Object Manipulation in 3D Space

This wiki outlines the design decisions that have been made regarding the implementation of the Object Manipulation feature for Neptune.

## Overview

The idea behind the implementation is to create a single class called **`Manipulatable`**.
GameObjects can then be **`Manipulatable`** simply by attaching the script to them.
This allows for a flexible approach to supporting Object Manipulation dynamically.
An **`AxisHandle`** class will also be created so that the Engineer can specify which handles are to be visible in a simple manner.

## Implementation

### Designer's Experience

This class will have the following public values:

```C#
bool XPosManipulation    // Whether or not the object can be manipulated on the X axis  
bool YPosManipulation    // Whether or not the object can be manipulated on the Y axis
bool ZPosManipulation    // Whether or not the object can be manipulated on the Z axis
GameObject XYZHandles    // The GameObject that represents the XYZ Handles with which to manipulate this object
bool RRotManipulation    // Whether or not the object can be manipulated on the R axis
bool PRotManipulation    // Whether or not the object can be manipulated on the P axis
bool YRotManipulation    // Whether or not the object can be manipulated on the Y axis
GameObject RPYHandles    // The GameObject that represents the RPY Handles with which to manipulate this object
```

This allows the designer to simply check the axes on which an object is to be manipulated.

### Engineer's Experience

The Engineer will be able to take the state of the public values and update the respective handles' **`AxisHandle`** script to update the proper visibility. This allows for the X manipulation handle to be hidden if the object cannot be manipulated on that axis.

The **`Manipulatable`** class will do the work in terms of actually manipulating the object in the following way:
```C#
/*
if (mouse button was pressed)
{
    Raycast to world space and check what object is being hit
    If the object's tag is set to "AxisHandle", get the axis it represents from it's "AxisHandle" class
    if (axis it represents is enabled (via the public values))
    {
        initiate drag keeping track of state
        track current object's value on this axis
        track mouse position
    }
}
if (mouse button was released)
{
    if (was dragging)
        stop dragging
}
if (is dragging)
{
    check delta mouse position on respective axis
    update object position based on difference from starting position to current position
}
*/
```

The **`AxisHandle`** class will simply have public functions to toggle/set/get handle visibility.
Each axis will be denoted within an enum for ease of use throughout the code.
```C#
public enum
{
    XPos,
    YPos,
    ZPos,
    RRot,
    PRot,
    YRot,
}
```