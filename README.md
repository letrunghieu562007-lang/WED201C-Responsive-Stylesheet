# Colors! — Responsive Stylesheet

Week 2 peer-graded assignment for Advanced Styling with Responsive Design.

Open `index.html` in a browser or deploy the contents of this folder to GitHub Pages.
No build step, external dependencies or JavaScript are required.

## Responsive behavior

| Viewport width | Layout | Card width | Image maximum height |
| --- | --- | --- | --- |
| Below 772px | 1 column | 90vw | No viewport-based cap |
| 772px–997px | 2 columns | 45vw | 30vh |
| 998px and above | 3 columns | 30vw | 30vh (inherited) |

The original nine image assets and assignment text are retained. The stray closing
`div` tag was removed, and the stylesheet uses mobile-first rules with exactly two
media queries. Images use `object-fit: contain` to preserve their proportions.
