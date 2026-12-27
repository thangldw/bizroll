# BizRoll

A board game about building a city empire, for 2–4 players. Buy property, raise the rent, outbid your rivals and survive the crises.

**[Play in the browser](https://thangldw.github.io/bizroll/)**, alone against bots or online with friends. No account needed. In Vietnamese, English and Japanese, on desktop and phones.

## About this repository

It holds only the built files that GitHub Pages serves. They are generated from the source repository, `thangldw/bizroll-game` (private), so do not edit them by hand: the next release replaces them.

| Path | Purpose |
| --- | --- |
| `index.html`, `assets/`, `favicon.svg` | The game |
| `support/` | Images for the support dialog |
| `release.json` | Deployed version, source commit and manifest hash |

Online rooms run on a separate Cloudflare Worker, released from the source repository. To roll back the page, restore an earlier commit here, after checking that it still works with the current Worker.

## License

[Apache License 2.0](LICENSE). See [NOTICE](NOTICE).
