# unick-btn-29-06

Browser prototype. See [index.html](index.html) for the entry page.

## Identify the stylesheet that actually renders

[`index.html`](index.html) links [`main.css`](main.css) directly. The separate [`main.scss`](main.scss) is not loaded by the browser. When a change to the SCSS source does not appear in the scene, check the loaded stylesheet before modifying SVG paths. If editing SCSS for future reuse, explicitly regenerate the browser CSS and compare the result with the current appearance; the markup does not perform this build step.
