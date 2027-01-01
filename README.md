# eputnam77.github.io

Source for <https://eputnam77.github.io/> — a portfolio hub for Eric Putnam's projects:
documentation tools, games, home and health apps, and data tools.

Static HTML and one stylesheet. No build step, no dependencies, no JavaScript required
to render the content.

## Structure

```
index.html                              Hub: bio + project index
404.html                                Not-found page
assets/site.css                          Shared stylesheet
projects/<slug>/index.html               One landing page per project
robots.txt                               Crawl rules (search + AI agents)
sitemap.xml                              All page URLs
google0cde9c59b4e847f2.html              Google Search Console ownership check (keep)
llms.txt                                 Plain-text digest for AI agents
.nojekyll                                Serve files as-is, skip Jekyll
```

## Projects listed

| ID | Project | Page | Repository or status |
| --- | --- | --- | --- |
| EP-003 | DocReview360 | [/projects/docreview360/](https://eputnam77.github.io/projects/docreview360/) | [repo](https://github.com/eputnam77/DocReview360) |
| EP-001 | FedStyleValidator | [/projects/fedstylevalidator/](https://eputnam77.github.io/projects/fedstylevalidator/) | [repo](https://github.com/eputnam77/FedStyleValidator) |
| EP-010 | Putnam Racing Academy | [/projects/putnamracingacademy/](https://eputnam77.github.io/projects/putnamracingacademy/) | In development |
| EP-007 | PieceFirst Chess | [/projects/piecefirstchess/](https://eputnam77.github.io/projects/piecefirstchess/) | [repo](https://github.com/eputnam77/PieceFirstChess) |
| EP-009 | FullHouse | [/projects/fullhouse/](https://eputnam77.github.io/projects/fullhouse/) | In development |
| EP-008 | Third Wind | [/projects/thirdwind/](https://eputnam77.github.io/projects/thirdwind/) | In personal use |
| EP-014 | Racing Reflex | [/projects/racingreflex/](https://eputnam77.github.io/projects/racingreflex/) | [repo](https://github.com/eputnam77/racing-reflex) |
| EP-013 | TileFirst Mahjong | [/projects/tilefirstmahjong/](https://eputnam77.github.io/projects/tilefirstmahjong/) | [repo](https://github.com/eputnam77/TileFirstMahjong) |
| EP-011 | StoneFirst Go | [/projects/stonefirstgo/](https://eputnam77.github.io/projects/stonefirstgo/) | [repo](https://github.com/eputnam77/StoneFirstGo) |
| EP-012 | PieceFirst Checkers | [/projects/piecefirstcheckers/](https://eputnam77.github.io/projects/piecefirstcheckers/) | [repo](https://github.com/eputnam77/PieceFirstCheckers) |
| EP-004 | DocEditorPlayground | [/projects/doceditorplayground/](https://eputnam77.github.io/projects/doceditorplayground/) | [repo](https://github.com/eputnam77/DocEditorPlayground) |
| EP-002 | SellingPriceEstimator | [/projects/sellingpriceestimator/](https://eputnam77.github.io/projects/sellingpriceestimator/) | [repo](https://github.com/eputnam77/SellingPriceEstimator) |
| EP-005 | SimpleDocReview | [/projects/simpledocreview/](https://eputnam77.github.io/projects/simpledocreview/) | [repo](https://github.com/eputnam77/SimpleDocReview) |
| EP-006 | TopStateHeatmap | [/projects/topstateheatmap/](https://eputnam77.github.io/projects/topstateheatmap/) | [repo](https://github.com/eputnam77/TopStateHeatmap) |

Projects are listed in display order. To reorder them, update the homepage list and its
JSON-LD, `sitemap.xml`, `llms.txt`, and this table. Project pages show a category
(Documentation, Game, Home & Health, or Data) instead of a number, so they don't need to change.

Catalog IDs (`EP-001` and up) were first assigned by the date each repository was created
on GitHub. An ID never changes and is never reused. Number each later project one above the
highest ID in use, whatever its position in the list. The sequence can have gaps.

## Discoverability notes

Each page carries a `<title>`, a `meta description`, a canonical URL, Open Graph tags,
and JSON-LD structured data. The hub declares a `Person` plus an `ItemList` of all
projects; each project page declares a `SoftwareApplication`, a `BreadcrumbList`, and —
where it answers real questions — a `FAQPage`.

`robots.txt` explicitly allows the major search and AI crawlers. `llms.txt` gives agents
a single plain-text digest of every project so they do not have to reconstruct it from
the HTML.

Project paths intentionally live under `/projects/<slug>/` rather than at the repository
name, so a repository can later publish its own GitHub Pages site at
`eputnam77.github.io/<RepoName>/` without colliding with this one.

## Local preview

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. Root-relative paths (`/assets/site.css`) require
serving from the repository root rather than opening files directly.

## Deployment

GitHub Pages serves `main` at the repository root. Pushing to `main` publishes.
