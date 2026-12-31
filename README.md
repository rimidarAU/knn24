# knn24
The site at knn24.egodeathsquad.au. Plain files, no build step; GitHub Pages serves `main`.

One page: `/`, KNN 24 NEWS. The TV, Opinion and News subpages were removed on 31 December 2026; they are still in the history (commit b246646).

- The script is worked out from the UTC hour, so every device has the same one. Changing any line reshuffles the rest of that day.
- When a file changes, raise its `?v=` tag in `index.html`.
- The page has a strict Content-Security-Policy: no inline scripts and no style attributes.
