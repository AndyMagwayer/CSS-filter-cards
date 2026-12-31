# CSS-filter-cards

Open [index.html](index.html) to inspect the browser exercise.

## Verify the blurred layer's paint extent

The sibling rule in [main.css](main.css) blurs non-hovered `.card__background` layers by 20px, while a related hover rule scales the target layer to 1.05. `.card` does not establish an overflow clip. Compare the card edges and the 24px grid gutter during a hover: a colored fringe outside the tile can be filter paint rather than a grid-sizing issue. In a derivative that needs strict tile boundaries, constrain the decorative background separately from focus outlines and link text.
