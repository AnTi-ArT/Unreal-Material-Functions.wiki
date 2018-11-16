# Remap 0 to 1
This "wraps" a value over 1.0 back into the 0.0 to 1.0 range. I need this a lot and couldn't find an Engine function to do this (well, fmod 1 maybe...). For example 5.3 will not be clamped to 1, but will result in 0.3.

![](../raw/master/Documentation/Nodes/UVRemap_0-1.png)

## Input
- A float Vector 2. For example an UV. But it works just as well with scalars.

## Examples
The obvious use case is to put values into UV range. And it is also useful for "circular data" like Color Hue or degree of angles or anything else where you have to "pass over the origin".