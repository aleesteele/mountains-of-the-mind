# Mountains of the Mind

An interactive poem hidden in ASCII mountains.

Hover over a mountain to open its verse, then click each word to turn it from English to Spanish. When a whole verse has been translated, its mountain fades. When a range has gone, the next one appears: Korea, the Rockies, the Enchantments, Lake Geneva and Mont Blanc, the Himalayas, and the Picos de Europa.

The first range is drawn after the Irworobongdo, the Korean painted screen of the sun, moon and five peaks.

## Running it

Everything is in `index.html`. Open it in a browser. There is nothing to install or build. The font, Nanum Gothic Coding, loads from Google Fonts.

## Changing it

These are all in the `<script>` section of `index.html`:

| To change | Look for |
|---|---|
| The poem | `VERSES` |
| Which verse sits on which mountain | `PAGES` |
| The pause and the fade | `PAUSE`, `FADE`, `EMPTY`, `ARRIVE` |
| The satellites | `FLEET` |
| The traffic in the Rockies | `LANES` |
| The size of the frame | `ROOM` |
