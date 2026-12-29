# unick-btn-29-06

Source: [entry page](index.html).


## Keep the night scene above the day scene

[main.css](main.css) positions `.layer1` and `.layer2` identically and gives each `transform: scale(1.01)`; `.layer1` remains opaque while the alternate `.layer2` becomes opaque in `light-mode`. They depend on paint order because neither is assigned a distinct z-index. If moving SVG wrappers, verify `.layer2` still paints above `.layer1` during the transition instead of hiding behind the opaque original.
