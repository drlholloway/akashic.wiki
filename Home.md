# Akashic

Akashic is a searchable reference library of DIY guitar-pedal circuits. It is built from the
build documents that PCB vendors publish, plus schematic-only sources: blogs, a schematic
archive, layout sites and fab project pages. For every circuit it records what it is based
on, the vendor and price with a buy link, the build document, controls and enclosure, and a
parsed parts list with normalized values. Because every source lands in one database, it can
answer questions no vendor site can: every Rat derivative, every circuit that uses an LM308,
every three-knob 125B board.

- The library: https://akashic.cryptideffects.com
- How to use the site (search, filters, parts, What can I build): the in-site
  [guide](https://akashic.cryptideffects.com/guide)
- Source code: https://github.com/drlholloway/akashic

This wiki is for contributors: people who want to report an error, run the scraper, fix a
parse, add a vendor or understand how the data is made.

## Contents

| Page | What it covers |
|---|---|
| [[Reporting errors]] | Wrong parts lists, missing vendors and site bugs; how hand fixes land |
| [[Getting started]] | Prerequisites, setup, a first scrape, export, running the app locally |
| [[How the data is made]] | The pipeline from vendor page to static site; parsers, provenance, delisting, what is and isn't published, leaving Akashic |
| [[Adding a vendor]] | The adapter interface and the registration checklist |
| [[Fixing a parse]] | Re-run from cache, compare stats, read the audit, write a correction |
| [[Releasing]] | The weekly refresh, deploys, the changelog and Dependabot |
| [[The graph]] | The graphify graph of the library and the `akashic-graph` MCP server |

## Repository layout

```
scraper/   Python package `pcblib`: vendor adapters, document parsers, SQLite, JSON export
app/       SvelteKit static PWA (Svelte 5, adapter-static, every page prerendered)
data/      library.sqlite, raw/ and cache/ (git-ignored); archive/ (committed)
scripts/   refresh.sh, deploy.sh, install-refresh.sh, graphify_export.py
```

`README.md` in the repository holds the source table and the command reference;
`CONTRIBUTING.md` the pull request checklist; `PRODUCT.md` and `DESIGN.md` the product and
visual decisions.
