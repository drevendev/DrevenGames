# Dreven Games Public Documents

This repository hosts public static documents for Dreven Games projects.

## Google Play

- [Circlanoid Privacy Policy](docs/google-play/privacy-policies/circlanoid/)

GitHub Pages URL:

```text
https://drevendev.github.io/drevengames/google-play/privacy-policies/circlanoid/
```

## IncrementalDB

- Idle Fantasy Shop · [Public JSON feed](https://drevendev.github.io/DrevenGames/incrementaldb/idle-fantasy-shop/updates.json) · [Source](docs/incrementaldb/idle-fantasy-shop/updates.json)

Each game has a stable feed at `docs/incrementaldb/<game-slug>/updates.json`.
Once a release is playable, prepend its player-facing notes to `updates`.
Use a unique version string, a title and Markdown content. Keep older entries
in order and use public links only.

After deployment, check the public feed and its first version. Register the
GitHub Pages URL once per game in [IncrementalDB](https://www.incrementaldb.com/json-updates).
IncrementalDB checks the URL every 24 hours.
