# CSS Filter Cards

## Keep headings readable on narrow cards

In [main.css](main.css), `.card__heading` uses `word-spacing: 100vw`. That is a viewport-wide gap and can force most words onto separate lines even when a normal phrase would fit. The text is positioned over the image instead of deciding the height of the card.

When replacing the sample heading in [index.html](index.html), try a longer real title at 375 px. If the text runs past the card, inspect word spacing first; resetting it to normal in DevTools lets you judge the layout without changing the image treatment.
