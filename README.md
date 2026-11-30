# Santeo Audio catalog

Product list and downloads for the Santeo Software Center.

- `catalog.json` lists every plugin. The Software Center reads it from
  `https://raw.githubusercontent.com/sandervarhaug/santeo-catalog/main/catalog.json`.
- `icons/` holds product artwork, referenced from `catalog.json`.
- Plugin zips are attached to this repository's Releases, one release per plugin version
  (tag `<product-id>-v<version>`).

To publish a new plugin version, run `scripts/package-plugin.ps1 -Repo sandervarhaug/santeo-catalog -Publish`
from the Software Center project, then commit and push `catalog.json`.
