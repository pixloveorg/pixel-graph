# pixel-graph

A drawing, not a work log. The commits in this repository are empty and back-dated on
purpose: each one is a pixel in [pixloveorg](https://github.com/pixloveorg)'s contribution
graph. Pick a year next to the graph to see its picture: 1990–2021 the year with an icon
of its time, then the story of [Pixlove](https://pixlove.org/), a pixel-art editor and
community.

`node draw.mjs preview` prints every year in the terminal; `node draw.mjs build` rebuilds
the history from the drawings.

## The years to come

From 2027 the current year says PIXLOVE, drawn a pixel a day in
[pixel-graph-live](https://github.com/pixloveorg/pixel-graph-live). On 1 January the finished year
gets its own picture here, its number and an icon (`FUTURE_ICONS` in `draw.mjs`), and
pixel-graph-live is deleted and begins again with the new year. This repository is only ever
added to. `node draw.mjs preview 2027 2028` shows the pictures, `node draw.mjs live 2027` the
PIXLOVE of a year in progress.
