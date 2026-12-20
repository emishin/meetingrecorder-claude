# Rules for Claude sessions in this repository

- This repository is public: no user data, keys or internal notes in code, tests or pull requests.
- Before a merge run `npm test`. GitHub runs it on every pull request, on Node 18 and 24; merge only when `Check` is green.
- The server is read-only and makes no network requests. The README promises that, so keep it true.
- The version is in `package.json`, `manifest.json` and `.claude-plugin/plugin.json`: change all three together.
