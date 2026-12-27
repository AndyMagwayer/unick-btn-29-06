# unick-btn-29-06

Source: [entry page](index.html).

## Review the first-render animation separately from mode transitions

[main.css](main.css) animates `.sun` with `fadeIn 2s 2s both`, so it has a two-second entrance delay and retains its animated opacity. The mode-dependent sun displacement is a separate transform with a five-second transition. Wait for the entrance to finish before judging a theme-transition preview; otherwise the delayed opacity change can be mistaken for a theme-switch visibility bug.
