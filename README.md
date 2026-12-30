# CSS-filter-cards

Source: [index.html](index.html).

## Choose a readable fallback for failed photo loads

The sample card backgrounds in [index.html](index.html) all use external image URLs, while `.card__background` in [main.css](main.css) does not declare a fallback background color. If an image fails, the card text can appear directly over the shared hero gradient instead of the intended photo. Block only an image request in a local test, keep the other images loaded, and evaluate the card's label against the fallback. Give each tile a stable background color in a derivative.
