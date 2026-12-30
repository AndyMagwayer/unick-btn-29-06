# unick-btn-29-06

Source: [entry page](index.html).

## Keep SVG definition IDs unique in multiple previews

[index.html](index.html) references inline mask and paint-server IDs through `url(#...)`. When reusing more than one copy of the phone illustration on a single page, duplicate IDs can resolve to the wrong copy of a gradient or mask. Give each instance distinct IDs and update all of its local references together. Inspect both scene layers after duplication; changing only a path's fill would not resolve the duplicate identifiers.
