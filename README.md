# unick-btn-29-06

Source: [entry page](index.html).

## Separate reduced-motion artwork from the state transition

[main.css](main.css) runs `bg-anim` indefinitely, while the landscape elements use staggered entrance animations and multi-second CSS transitions. A reduced-motion adaptation should disable the infinite animation and entrance effects, disable or shorten transitions, and retain the `.light-mode` target values. Inspect both static scene endpoints in a test fixture; merely stopping `bg-anim` does not remove the remaining movement.
