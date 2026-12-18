# BizRoll (production build)

Generated static files for BizRoll, served by GitHub Pages at <https://thangldw.github.io/bizroll/>.

This is a deployment repository. Source code, tests, the Cloudflare Worker and release tooling live in [`thangldw/bizroll-game`](https://github.com/thangldw/bizroll-game). Do not edit files here by hand.

## Current release

[`release.json`](release.json) records what is deployed: bizroll-game **2.7.2**, source commit `ce9f3d5`, 93 files. Online play runs on the separate Cloudflare Worker `bizroll-api`, which is deployed from the source repository.

## Contents

| Path | Purpose |
| --- | --- |
| `index.html`, `assets/`, `favicon.svg` | App entry point and hashed JS, CSS, fonts and images |
| `support/`, `support-tokens.css` | Support dialog images and styles |
| `release.json` | Source version, commit and manifest hash |
| `.nojekyll` | Disables Jekyll on GitHub Pages |

`index.html` also loads `/js/analytics.js`, `/js/support-dialog.js` and `/css/support-dialog.css` from [`thangldw.github.io`](https://github.com/thangldw/thangldw.github.io), so changes there affect BizRoll.

## Updating

From a clean checkout of `bizroll-game`:

```sh
npm ci
npm run release:check
npm run release:sync -- /absolute/path/to/bizroll
```

`release:sync` replaces the generated files with the validated build and keeps `README.md`, `LICENSE`, `NOTICE` and `.gitignore`. Review the diff (no `.env` files, source maps or secrets), commit with the source SHA in the message, push, then run `npm run test:e2e:prod` in the source repository.

To roll back, restore the last good commit here and push. That does not roll back the Worker, so check frontend and Worker compatibility.

## License

[Apache License 2.0](LICENSE). See [NOTICE](NOTICE).
