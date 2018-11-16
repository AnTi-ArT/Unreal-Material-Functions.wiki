# Cut at Threshold V1 (aka scalar)
This takes one scalar (or a stream of scalars, like a one-channel gradient), compares it to a threshold value and outputs 0.0 when lower, and 1.0 when above. Basically one can cut gradients into bands of pure black and white.

![](../raw/master/Documentation/Nodes/CutAtThreshold-V1.png)

## Input
- B/W In: A value or gradient or channel. Defaults to a linear, horizontal Gradient Black to White (the U of a default TexCoord)
- Threshold: The value that marks the "cut" between Black and White. Defaults to 0.5

## Examples
- "Posterize" a greyscale texture
- Mask parts of a Gradient. This can even be animated or dynamic. For example used in the [[MaskAngular]] material function to cut slices off a conical Gradient.

## Improvements
I'm thinking about changing the output of "Value == Threshold" to 0.5

## See also
- [[CutAtThreshold-V2]]
- [[CutAtThreshold-V3]]
- [[CutAtThreshold-V4]]