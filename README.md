# tesserarius-catalogue

The public files of **Tesserarius**, the loyalty-card wallet for iPhone and Android, served by
GitHub Pages at `https://ivemberg.github.io/tesserarius-catalogue/`.

| File | What it is |
|---|---|
| `brands.json` | The shop catalogue: names, aliases, colours, domains and number hints of the shops, plus two remote switches (`logos.provider`, `ads.enabled`). Both apps download it at most once a day, with an ETag, and use it only if it has the same `schemaVersion` and a higher `version` than the copy bundled in the app. |
| `privacy/` | The app's privacy policy, in Italian (`privacy/`) and English (`privacy/en/`). |

`brands.json` is a copy of `spec/brands/catalogue.json` in the app's repository, where it is
validated against its schema and replayed by both apps' tests. It is changed there first and
copied here, with its `version` raised.

Tesserarius is not affiliated with, endorsed or sponsored by the shops listed. All trademarks
belong to their respective owners. To report a problem with a brand, write to
ivojuniorbettini@gmail.com.
