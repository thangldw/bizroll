# BizRoll production artifact

Generated static files for the BizRoll website, served by GitHub Pages at <https://thangldw.github.io/bizroll/>.

> This is a deployment repository. Application source, tests, the Cloudflare Worker and Durable Object code, and release tooling live in [`thangldw/bizroll-game`](https://github.com/thangldw/bizroll-game). Do not develop here.

The current artifact is built from bizroll-game **2.7.0** (`8baea04`, a frontend-only change; the Worker is unchanged). Online play runs on Cloudflare Workers with SQLite-backed Durable Objects. A git tag in the source repository does not identify the deployed Pages artifact or Worker version, so record both for every release. Commits on `bizroll-game` `main` after `v2.7.0` are not deployed yet.

## Contents

| Path | Purpose | Edit by hand? |
| --- | --- | --- |
| `index.html` | Application entry point | No |
| `assets/` | Hashed JavaScript, CSS, fonts and images | No |
| `favicon.svg` | Site icon | No |
| `support/`, `support-tokens.css` | Images and styles for the voluntary support dialog | No |
| `.nojekyll` | Disables Jekyll processing on GitHub Pages | No |
| `README.md`, `.gitignore`, `LICENSE`, `NOTICE` | Repository documentation and metadata | Yes |

`index.html` also loads `/js/analytics.js`, `/js/support-dialog.js` and `/css/support-dialog.css` from the root site ([`thangldw/thangldw.github.io`](https://github.com/thangldw/thangldw.github.io)); changes there affect BizRoll too.

Hashed filenames change between releases. Never patch generated JavaScript or CSS directly: the change is lost on the next deployment and cannot be validated from source.

## Release procedure

From a clean checkout of `bizroll-game`:

```bash
npm ci
npm run release:check
npm run release:sync -- /absolute/path/to/bizroll
```

`release:sync` only accepts an absolute path to a clean checkout of this repository (`origin` must be `thangldw/bizroll`). It replaces the generated contents with the validated `dist/` output, keeps `.git/`, `.gitignore`, `README.md`, `LICENSE` and `NOTICE`, and fails if the copied file set or hashes differ from `dist/`. Then:

1. Review every addition, modification and deletion. Generated files must not include `.env` files, source maps, TypeScript source, database dumps or credentials.
2. Commit with the source commit SHA in the message and push.
3. After GitHub Pages finishes, run `npm run test:e2e:prod` from the source repository and check the site in a fresh browser session.

Deploy the Worker before Pages when a release needs both. Full deployment, backup, rollback and incident procedures are in the source repository's [Cloudflare operations runbook](https://github.com/thangldw/bizroll-game/blob/main/docs/cloudflare-operations.md).

## Rollback

Restore the last known-good artifact commit, push it, wait for GitHub Pages and rerun the production smoke test. A web rollback does not roll back the Worker or Durable Object data, so check client/backend compatibility. The legacy Supabase backend is no longer hosted and is not a rollback target.

## Security

- Never commit secrets, database exports, real environment files or source maps.
- Worker session and operations secrets must never enter frontend bundles.
- Report suspected vulnerabilities privately to the repository owner.

## License

[Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for scope.
