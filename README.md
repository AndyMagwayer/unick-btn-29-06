# unick-btn-29-06

Source: [entry page](index.html).

## Check transforms during the mountain entrance

[`main.css`](main.css) assigns a composite transform to `.mountain3`, but a later equally specific `[class*="mountain"]` rule assigns just the shared Y offset; this overrides the earlier X translation and scale. The entrance animation also controls the same transform property. Inspect the computed transform after the two-second entrance plus the stagger; preserve all intended components in one transform or separate nested groups when adapting the artwork.
