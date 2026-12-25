# unick-btn-29-06

SVG landscape scene styled in [main.css](main.css), embedded in [index.html](index.html).

## Compare the phone outline and inner scene at small heights

The outer `.device` SVG has a fixed 278×555 viewport, while `.container` is 263px wide with `height: 100vh` and `max-height: 525px`. As the viewport becomes shorter than 525px, the inner scene can shrink while the outline still has its fixed dimensions, and `body` hides overflow. For an embedded or mobile preview, inspect the device and inner scene together before modifying individual mountain paths. A responsive wrapper should scale both dimensions proportionally rather than rescale only the decorative frame.
