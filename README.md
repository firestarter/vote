# vote

The vote page of FirestarterMC, served at vote.firestartermc.com by GitHub Pages (see `CNAME`).

It is one static page: `index.html`, `css/styles.css` and the images in `img/`. There is no build step. Open `index.html` in a browser to preview a change, and it goes live when it reaches `master`.

## Changing the vote sites

Each site is one `<a class="site-button">` link in `index.html`.

- The first five count toward the streak.
- Links that also have the class `optional` are extra sites.
- The two after "Having trouble?" are backups.

The visible text of a link is only its number, so give every link a `title` and an `aria-label` with the name of the site.
