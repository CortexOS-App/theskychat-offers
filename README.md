# theskychat-offers

Static offers backend for The Sky Chat (M5 test fixture). Plain JSON on
GitHub Pages per the offers module spec: `config.json` is the kill switch,
`bundles/{IATA}.json` are hand-curated per-destination offer bundles.

Nothing sensitive lives here — this repo is public by design. The
`/events` endpoint is NOT served here (Pages is static); apps queue and
retry events until a real endpoint exists.

Flip the kill switch by setting `offersEnabled` to `false` and pushing.
