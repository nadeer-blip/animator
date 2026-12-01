# animator

This extension adds a color system driven by the position slider. A new ColorLine(start, end, hue) shape lets a drawing give each line its own color, where the hue is a number from 0 to 360 that the user's draw function computes. Because draw already receives the slider value, a drawing can tie hue to it, so dragging the slider shifts the colors of the whole picture, and it can also vary hue per line (by index or position) to make rainbow gradients. I'm adding the new Shape variant, a constructor in the evaluator, rendering support that turns a hue into an HSL color, and example drawings that show the effect. Existing drawings still work unchanged.

In the last three example drawings, I show 3 different types of prisms that shoot out the light spectrum, with another slider that changes their shape as well as changes the hues. 
