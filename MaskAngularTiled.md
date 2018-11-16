# Mask Angular Tiled

This function is just a convenience Wrapper for [[MaskAngular]] that makes it easier to build tiled circular elements like Radial Menus. 

![](../raw/master/Documentation/Nodes/MaskAngularTiled.png)

## Inputs
- Pieces: How many even pieces the circle should have. The "start" is at the left at 9 o'clock. So you might want to rotate the whole thing if you want the symmetry pointing upwards at uneven number of pieces.
- Selected: The one piece that should be unmasked (white). Starts at 0 and also at 9 o'clock to the left. There is no validation if the "selected" piece is actually higher then the pieces input. It's also not possible to select more then one piece.

## Example
Works really well for radial menus. An easy solution is to have two versions of the ring graphics: completely selected and unselected and then use the Angular Mask to lerp between them. This material then can be used on a Image component in a widget and can be controlled with a blueprint and Get Effects Material as a target to Set Material Parameter. The blueprint takes also care of all the logic like going back to zero when the last piece was selected.

![](../raw/master/Documentation/Examples/MaskAngularTiled-01.png)
![](../raw/master/Documentation/Examples/MaskAngularTiled-02.png)
![](../raw/master/Documentation/Examples/MaskAngularTiled-02.gif) (the star icons are separate widgets)