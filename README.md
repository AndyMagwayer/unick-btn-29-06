# unick-btn-29-06

Source: [entry page](index.html).

## Check native nesting when integrating the stylesheet

The `.light-mode` rules in [main.css](main.css) contain nested selectors for the sun, moon, clouds and alternate layer. Unlike [main.scss](main.scss), this file is sent directly to the browser. On an older browser without compatible CSS nesting, the base scene may render while the alternate rules fail. Inspect the nested rule in DevTools or flatten it in a future compatibility build; test by temporarily applying `light-mode` to the container.
