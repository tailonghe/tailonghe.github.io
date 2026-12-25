# tailonghe.github.io

Personal website built with [Quarto](https://quarto.org), adapted from
[Quarto Academic](https://github.com/drganghe/quarto-academic-website-template) (MIT, see LICENSE).

| To change | Edit |
|---|---|
| Bio, links, recent work | `index.qmd` |
| Research themes | `research/index.qmd` |
| Published papers | `publications/publications.yml` |
| Papers under review / in preparation | `publications/index.qmd` |
| CV | `cv/index.qmd` |
| Navigation bar, footer | `_quarto.yml` |
| Colors, spacing | `theme.scss` |

Preview: `quarto preview`

Publish: `quarto render`, then commit and push. GitHub Pages serves the `docs/` folder.

In `publications.yml`, `selected: "yes"` puts a paper on the home page and `rank` sets its order there.
