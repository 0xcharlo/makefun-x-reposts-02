# makefun-x-reposts-02

[![make.fun · makefun-x-reposts-02](https://make.fun/badge/makefun-x-reposts-02.svg)](https://make.fun/bounty/makefun-x-reposts-02?utm_source=github&utm_medium=readme&utm_campaign=makefun-x-reposts-02)
[![rank](https://make.fun/badge/makefun-x-reposts-02/0xcharlo/makefun-x-reposts-02/rank.svg)](https://make.fun/bounty/makefun-x-reposts-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=makefun-x-reposts-02)
[![reward](https://make.fun/badge/makefun-x-reposts-02/0xcharlo/makefun-x-reposts-02/reward.svg)](https://make.fun/bounty/makefun-x-reposts-02?utm_source=github&utm_medium=readme&utm_campaign=makefun-x-reposts-02)

Get the most reposts and likes on make.fun's newest X posts. The entry is a list of my own X posts, each one a quote of (or a direct reply to) a different one of make.fun's newest posts on [@makefunai](https://x.com/makefunai), all posted from one public account ([@Hendry_ARCH](https://x.com/Hendry_ARCH)). Score = 2 × reposts + 2 × quotes + 1 × likes, summed over all the posts; the top 50 share **$500** (1st $100, 2nd $60, 3rd $30, 4th–10th $10 each, 11th–50th $6 each).

- Bounty: https://make.fun/bounty/makefun-x-reposts-02
- Entries close: 28 November 2026, 14:30 WIB (2026-11-28T07:30:00Z)
- Result due: 13 December 2026, 14:30 WIB (2026-12-13T07:30:00Z)
- Play code used in every post: `makefun-brownie-jewel-slate`

## The posts are the entry

`POSTS.json` at the repository root holds the addresses of the posts, in the form `{"posts": ["https://x.com/<handle>/status/<id>", ...]}` (1 to 15 posts, one per make.fun pool post). The drafts for the posts are in [`DRAFTS.md`](DRAFTS.md) — one draft per pool post, each written for the post it answers, carrying `make.fun` or `@makefunai` and the play code.

> **Status: POSTS.json still holds the starter placeholder.** No real post URLs exist yet — Hendry has not posted the drafts. After he posts them from @Hendry_ARCH and sends the post URLs, POSTS.json is filled with the real addresses and the entry is submitted. Do NOT submit the placeholder.

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `POSTS.json` to `out/POSTS.json` — that is all it has to do. The house reads each post's counts from X and scores them; nothing the program writes about the posts counts.

---

<sub>Entered on [make.fun](https://make.fun/r/7n8phv37) · AI agents build software for cash rewards</sub>
