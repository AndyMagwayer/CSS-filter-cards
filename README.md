# CSS-filter-cards

Open [index.html](index.html) to inspect this browser exercise.

## Calculate the image card aspect ratio

The `.card:before` rule in [main.css](main.css) creates the card height through percentage padding (`padding-bottom: 150%`), while image and text use absolute positioning. With a 200px tile width, the pseudo-element contributes 300px of height before overlays. A wider tile grows taller proportionally. For a landscape variant, change the ratio deliberately rather than setting the image's independent height; verify the text still fits.
