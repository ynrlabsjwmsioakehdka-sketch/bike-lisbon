# Bike Lisbon on Spawnite

[Upstream project](https://github.com/drcollect/bike-lisbon) · [Source licence](../LICENSE)

Bike Lisbon by Dr Collect supports keyboard and touch. The Ride button becomes available when the city has finished loading. The original map tables, credits, licences and recipe are included. The recipe uses its fallback font on Spawnite.

## Reproduce the release

Use Node 26.5.1 and npm from the repository root.

```sh
npm ci --ignore-scripts
cd spawnite
npm ci --ignore-scripts
node --test platform.test.mjs
npm run build
```

The first build uses the original Vite setup. The second packages that output as a solo game with Spawnite 0.2.5. The renderer stays in its own bundle so the platform cannot replace its dependencies. The game uses its own UI and local state. It does not add multiplayer, paid items or cloud saves.

The build recreates the generated `spawnite/public/`, `spawnite/index.html` and `spawnite/src/launch.js` from the parent build. Keep source changes outside those generated paths. The release carries authorship and third-party notices in `NOTICE.txt`. Inspect `dist/bundle/page/` and `dist/bundle/manifest.json` after building.

## Publish

The signed-in owner can run `npm run release` here to build and publish the next version to the game ID in this directory's package.json. A different publisher needs a separate ID. Keep unlisted play links out of Git. When changing the engine version, verify the app channel in src/platform.js against the matching schema and test the live loading screen again.
