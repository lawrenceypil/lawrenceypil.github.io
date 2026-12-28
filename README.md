Backend for [my personal website](https://lawrenceypil.com).

## Setup
Requires Make, Jekyll, Node, Bun, and `pre-commit`.
Run `make init`.

## Update dependencies
1. Update the minimum versions in `package.json`.
2. Run `make update`.
3. Once the dev server has loaded, run `ctrl-C` to exit.

## Local link checking

Run `make proof` to build the site, check internal links/assets with HTMLProofer,
and verify flagged external links and social profiles using public APIs and
your installed Google Chrome. This runs entirely on your computer. Set
`CHROME_PATH` if Chrome is installed somewhere unusual.

Stage 2 confirms 404/410 and explicit account-missing evidence as broken. Bot
challenges, login walls, rate limits, and ambiguous private/unavailable profiles
remain uncertain. A missing browser or invalid stage-one input is an incomplete
check, rather than proof that a destination is dead. Ordinary uncertain findings
do not fail `make proof`; confirmed broken links exit 1, and incomplete checks
exit 2. Existing HTMLProofer internal failures still stop the build.

Browser/API verification is cached in `tmp/link-verification-cache.json`: healthy
results for 14 days, broken and uncertain results for 1 day. Reuse preserves the
original check date and refreshes referring pages/line numbers. Force a recheck:

```sh
make proof LINK_CHECK_ARGS=--fresh
```

To rerun only stage 2 after generating its input:

```sh
node scripts/verifyLinks.mjs --fresh
node scripts/verifyLinks.mjs --healthy-days 7 --broken-days 1 --uncertain-days 2
```

The cache durations apply to stage 2; HTMLProofer keeps its existing separate
two-week HTTP cache. `--fresh` refreshes the current stage-two candidates, rather
than rebuilding the site or bypassing HTMLProofer's cache. An input array of `[]`
is a valid empty run; a missing/malformed input file is a failure.

Results are written to:

- `tmp/link-report.json`: all stage-two results, with current source paths/lines,
  first-pass evidence, browser/API evidence, timestamps and cache markers.
- `tmp/link-report.html`: broken and uncertain findings grouped by source page.
- `tmp/link-report-summary.json`: completion status and counts.

Bluesky and Mastodon profiles use public APIs when supported, with browser
fallback for inconclusive API responses. Instagram, Facebook, and X need matching
profile evidence; a generic login page does not verify an account. No API keys,
browser downloads, or cloud setup are required.

Run the offline regression tests with `npm run test:links`.
