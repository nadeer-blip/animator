# animator

This extension adds a color system driven by the position slider. A new ColorLine(start, end, hue) shape lets a drawing give each line its own color, where the hue is a number from 0 to 360 that the user's draw function computes. Because draw already receives the slider value, a drawing can tie hue to it, so dragging the slider shifts the colors of the whole picture, and it can also vary hue per line (by index or position) to make rainbow gradients. I'm adding the new Shape variant, a constructor in the evaluator, rendering support that turns a hue into an HSL color, and example drawings that show the effect. Existing drawings still work unchanged.

In the last 2 example drawings, one is a prism that shoots the light spectrum with a hue changer slider, and another is just a rainbow pattern with a hue changer slider. 
