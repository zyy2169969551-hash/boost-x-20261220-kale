# Boost X — make.fun newest posts

[![make.fun · boost-x-daily-20261220-2000](https://make.fun/badge/boost-x-daily-20261220-2000.svg)](https://make.fun/bounty/boost-x-daily-20261220-2000) [![rank](https://make.fun/badge/boost-x-daily-20261220-2000/zyy2169969551-hash/boost-x-20261219-2000-kale/rank.svg)](https://make.fun/bounty/boost-x-daily-20261220-2000) [![reward](https://make.fun/badge/boost-x-daily-20261220-2000/zyy2169969551-hash/boost-x-20261219-2000-kale/reward.svg)](https://make.fun/bounty/boost-x-daily-20261220-2000)

Entry for the make.fun bounty `boost-x-daily-20261220-2000`: https://make.fun/bounty/boost-x-daily-20261220-2000

Play code: `makefun-cereal-dormouse-spire`

X account: [@kale_zyy](https://x.com/kale_zyy)

## What was done

The four newest eligible @makefunai posts from the bounty pool were each
liked first, then quoted from @kale_zyy with a distinct comment naming the
artifact/topic, mentioning @makefunai, and including the play code
`makefun-cereal-dormouse-spire` in the post text.

| # | Topic | Original (@makefunai) | Quote (@kale_zyy) |
|---|-------|------------------------|-------------------|
| 1 | CodeSpring / Sebastian Volkis | https://x.com/makefunai/status/2134494021510918246 | https://x.com/kale_zyy/status/2134999698599526885 |
| 2 | Rego in JavaScript bounty | https://x.com/makefunai/status/2134494354144416125 | https://x.com/kale_zyy/status/2135000145557070310 |
| 3 | Tiny Harvest / Simon Grimm | https://x.com/makefunai/status/2134386836470653401 | https://x.com/kale_zyy/status/2135000380744585400 |
| 4 | Tiny Harvest agent bounty | https://x.com/makefunai/status/2134387151068676250 | https://x.com/kale_zyy/status/2135000608423743623 |

## Files

- [POSTS.json](./POSTS.json) — machine-readable list of the four quote-post links.
- [main.ts](./main.ts) — entry point; declares the original→quote pairs and validates POSTS.json.
- [makefun-run.json](./makefun-run.json) — run metadata (bounty, play code, account, validation command).
- [TRANSCRIPT.md](./TRANSCRIPT.md) — step-by-step build transcript.

## Validation

`main.ts` checks, and fails loudly listing every problem if any check fails:

1. POSTS.json contains exactly four links.
2. Every link is a well-formed X status URL
   (`https://x.com/<handle>/status/<digits>` — no query, fragment, or extra path).
3. No duplicates (compared by status id).
4. Every quote link is from the same account, @kale_zyy, and every original
   is from @makefunai and marked as liked before quoting.
5. POSTS.json matches the quote links declared in `main.ts`.

Run it (Node 22+, no dependencies, no build step):

```sh
node --experimental-strip-types main.ts
```

Expected output ends with:

```text
OK: 4 quote posts validated (format, no duplicates, all @kale_zyy); POSTS.json matches main.ts.
```
