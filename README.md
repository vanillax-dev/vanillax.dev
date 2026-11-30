# vanillax.dev

Source of the documentation website for the **Vanilla X** mods for X4: Foundations,
starting with **Galaxy Trader**. Built with [MkDocs](https://www.mkdocs.org/),
[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) and
[mkdocs-static-i18n](https://github.com/ultrabug/mkdocs-static-i18n) (English and German).

## Layout

```
docs/en/...                  English pages (default language)
docs/de/...                  German pages (missing pages fall back to English)
docs/<lang>/galaxy-trader/   Galaxy Trader documentation
docs/assets/images/          Images shared by both languages
```

## Build locally

Requires Python 3.10 or newer.

```sh
python -m venv .venv
.venv/Scripts/activate        # Windows; on Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve                  # preview at http://127.0.0.1:8000/
mkdocs build --strict         # what CI should run: fails on broken links or anchors
```

## Credits and licence

The Galaxy Trader documentation is based on the original documentation written by
**GoAhead (Critical_Orbit)**, the creator of Galaxy Trader, and was converted from the old
Joomla site.

The documentation content is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE).

The site bundles [Mermaid](https://mermaid.js.org/) 11.17.2 (MIT License,
`docs/assets/javascripts/mermaid-LICENSE.txt`) so diagrams load without a CDN.
