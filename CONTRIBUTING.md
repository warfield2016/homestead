# Contributing to Homestead

Bug reports, test runs and pull requests are welcome.

## Most useful right now

The three commands have not yet been run together on a real rented server. If you try them, please
[open an issue](https://github.com/warfield2016/homestead/issues/new) with what happened, even if it
stopped halfway. The [tester guide](docs/TESTER-GUIDE.md) covers the steps, the cost and what to report.
[`docs/TESTING.md`](docs/TESTING.md) lists what is and isn't verified.

Use a test Farcaster account, and never put a recovery phrase, app key or passphrase in an issue.

## Run the checks

These are the checks CI runs. You need Node 22, and ShellCheck for the scripts.

```bash
cd client
npm ci
npm run typecheck
npm test
npm run build
```

```bash
shellcheck -x -s bash -S warning homestead scripts/lib.sh scripts/providers/*.sh scripts/remote/*.sh
```

```bash
cd site && npm ci && npm run build
```

To work on the client without a key, point it at any node in read-only mode. See
[Develop](README.md#develop).

## Pull requests

- Keep each pull request to one change, and say how you tested it.
- Add or update a test when you change how messages are built, signed or validated.
- The CLI has to run on the bash 3.2 that ships with macOS.
- Provider scripts spend real money. They must show the price and ask before creating anything.
- If you verified something on a real server, record it in [`docs/test-runs/`](docs/test-runs/).
