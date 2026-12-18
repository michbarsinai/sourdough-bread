# sourdough-bread

A GitHub Pages website for sourdough bread recipes and baking notes. The site
is authored in [AsciiDoc](https://asciidoc.org/) and published automatically
from the `main` branch.

## Build locally

Install [Asciidoctor](https://asciidoctor.org/), then run:

```console
asciidoctor -D _site index.adoc
```

Open `_site/index.html` in a browser to preview the site.

## Deploy

The GitHub Actions workflow in `.github/workflows/pages.yml` converts
`index.adoc` to HTML and deploys the generated site to GitHub Pages whenever a
change is pushed to `main`.
