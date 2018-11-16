# Angular Mask
The MaskAngular function produces a "pizza" slice cutout in Black and white that can be used as an alpha mask. This basically works by using an Conical (angular) greyscale Gradient and cutting it at certain grey values to 0.0 black and 1.0 white. This produces a black angular wedge at 9:00 o'clock left that grows clockwise from 0.0 to 1.0. To turn this into a "slice" that rotates around the center we need a second, slightly bigger (Size) wedge. Both are then combined to turn the overlap into one slice with Offset from 0 and a customizable size. To make sure that we can pass over point zero (e.g. Offset 0.9, Size 0.2 = End of the slice is at 1.1 aka 0.1...) there is the IF statement with the alternative calculation (Add instead of Multiply).

![](../raw/master/Documentation/Nodes/MaskAngular.png)

## Inputs
- Offset: The starting point in a range from 0.0 to 1.0 going clockwise from 9 o'clock (left). Right now, there is no safeguard to prevent values over 1.0 (I might add it)
- Size: Added to the Offset/Start and defines the end of the slice. Also 0.0 (0 degrees = black) to 1.0 (all 360 degrees = full white)... 0.5 would produce 180 degrees = splitting the circle in half.

## Dependencies
- [[GradientConical]]
- [[CutAtThreshold-V1]]
- [[UVRemap_0-1]]
- If you instead need to input the number of slices and which of those is "selected" look at [[MaskAngularTiled]]

## Examples
It should work well to mask a loading bar/circle. But it might also work to generate an arrow in any 2D direction.

## Possible Improvements
It is probably more lean to replace the generated [[GradientConical]]-node with a simple image texture of a conical b/w gradient.