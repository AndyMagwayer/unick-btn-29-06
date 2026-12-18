# unick-btn-29-06

## Trace the mountain offset

In [main.css](main.css), more than one mountain transform uses `translateY(var(--mountainY))`. Check the shared offset before adding different Y values to each path; it lets related layers move together while their individual X offsets remain in their own rules.
