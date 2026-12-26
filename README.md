# Landscape toggle prototype

## Distinguish the decorative toggle from state changes

The `.toggle` element in [index.html](index.html) is an empty `div`; the page includes no script to attach a click handler or toggle `light-mode`. [main.css](main.css) supplies the alternate-scene styles, but opening this snapshot does not establish interactive switching. In a local test fixture, add the `light-mode` class to the container in DevTools to preview the alternate scene independently of control wiring.
