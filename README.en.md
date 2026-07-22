# Enterprise PRD Toolkit

[繁體中文](https://github.com/skinnerlee1225/enterprise-prd-toolkit) · **English**

> Financial-grade PRD methodology, engineered into a set of Claude Skills.
> From a one-line idea to a build-ready blueprint engineers can code from and QA can test against.

## 🔗 See the output live (no download)

- [CEX Withdrawal Module PRD](https://skinnerlee1225.github.io/enterprise-prd-toolkit/examples/cex-withdrawal-prd.html)
- [Prop Trading Challenge PRD](https://skinnerlee1225.github.io/enterprise-prd-toolkit/examples/abc-prop-challenge-prd.html)

> Note: the example PRDs are written in Traditional Chinese — they are real output,
> not translated demos. The skills themselves work in any language you prompt them in.

This is not another "PRD generator." It is a product lead with 17 years in cross-border
fintech distilling the judgment accumulated across digital wallets, exchanges, KYC/risk
control, and digital-bank card programs into four reusable Claude Skills that hand off
to each other.

The difference is in the specifics: **equity-based drawdown, three-tier amount approval,
Maker-Checker four-eyes review, AML source-of-funds scoring, double-entry idempotency.**
These are not things a generic template contains. They are the checkpoints only someone
who has actually shipped regulated financial products knows to write down.

---

## What this solves

Most PRDs fail not because they are too short, but because:

- Rules are vague, so engineers come back with another round of questions ("Which tier does $10,000 fall into?")
- Edge cases get improvised in the room, and concurrency, idempotency, and timezones surface only after launch
- Back-office security controls get rewritten every time, and something is missed every time
- When AI writes the PRD, it presents guesses as established fact

Four mechanisms address this:

| Mechanism | What it does |
|---|---|
| **Build-blueprint standard** | Every requirement carries Given/When/Then acceptance criteria + edge cases, so engineering can build directly |
| **Financial-grade back-office security checklist** | IP allowlisting, 2FA, login freeze, Maker-Checker four-eyes, review thresholds — enforced, not optional |
| **Role boundaries** | Product requirements stay separate from technical decisions; the PM does not dictate implementation |
| **Anti-hallucination** | Anything unconfirmed is tagged `Assumption` / `Open Question` rather than dressed up as fact |

---

## What's inside

### `skills/enterprise-prd-writer/` — Enterprise PRD Writer
For regulated / payments / risk-control / cross-team work. A 20-chapter structure covering
permission matrices, NFRs, dependency management, financial-grade back-office security
(including four-eyes review), analytics/observability, rollout/rollback, and UAT.
Outputs **interactive HTML** by default (persistent TOC sidebar, scroll highlighting,
readability-friendly typography).

### `skills/prd-writer/` — Lightweight PRD Writer
For personal projects, single features, no compliance burden. Keeps the blueprint core
(acceptance criteria, complexity, screen states, out-of-scope) plus baseline back-office
security, and ships fast. Shares a "which version?" handshake with the enterprise skill —
say "write me a PRD" and it asks which one you want first.

### `skills/requirement-gap-finder/` — Requirement Gap Finder (exploration mode)
For a blank page, before any PRD exists. Takes five perspectives — PM / UI-UX / Backend /
Frontend / QA — and surfaces the gaps, edge cases, and easily-misread statements you have
not thought of yet. Every question comes with a recommended answer that takes a position.
Good for greenfield architecture, design exercises, and unfamiliar domains.

### `skills/test-case-writer/` — Test Case Generator
Picks up where the PRD ends. Expands the PRD's acceptance criteria (Given/When/Then) and
rules into test cases QA can execute directly: happy path, boundary values, failure paths,
concurrency/idempotency, permissions and security — plus a coverage summary and gap flags.
This is what closes the loop from requirement to acceptance.

**How the four hand off:**

```
Blank requirement ──→ requirement-gap-finder (diverge: five roles find the holes)
                             │
Direction exists ───────────┼──→ prd-writer (lightweight)   personal / small feature ──┐
                             └──→ enterprise-prd-writer      payments / risk / compliance ──┤
                                                                                            ↓
                                                        test-case-writer (AC → test cases)
                                                                                            ↓
                                                                        QA execution / sign-off
```

From finding the holes, to writing the spec, to generating the tests — requirement through
acceptance as a closed loop.

---

## Real output examples

`examples/` contains PRDs actually produced by these skills. Open them in a browser:

- **[`cex-withdrawal-prd.html`](https://skinnerlee1225.github.io/enterprise-prd-toolkit/examples/cex-withdrawal-prd.html)** — Withdrawal module PRD for a centralized exchange.
  Three-tier approval, hot/cold wallets, four-eyes disbursement, AML, double-entry idempotency.
  Demonstrates the depth of the financial-grade security and edge-case work.
- **[`abc-prop-challenge-prd.html`](https://skinnerlee1225.github.io/enterprise-prd-toolkit/examples/abc-prop-challenge-prd.html)** — Prop trading challenge PRD.
  Shows the full path from exploration mode to enterprise PRD, including system rules and
  risk/abuse analysis.

> Both are single HTML files with a persistent TOC sidebar and scroll highlighting. Readable offline.

---

## Installation

These are Skills for [Claude](https://claude.ai). Drop the folder you want into your Claude Skills directory:

1. Clone this repo, or download the folder you want from `skills/`
2. Place that folder (including its `SKILL.md`) into your Claude Skills location
3. Trigger it in conversation — e.g. "write me a PRD for a withdrawal feature," and the enterprise version takes over

All four skills work standalone, or combined along the hand-off chain above.

---

## Design philosophy

See [`docs/philosophy.md`](https://github.com/skinnerlee1225/enterprise-prd-toolkit/blob/main/docs/philosophy.md)
(written in Traditional Chinese): why a PRD is a build blueprint rather than a thinking
document, why role boundaries matter, and how to get AI to write a PRD without inventing things.

---

## About the author

**Simon Lee** — Product lead, 17 years in cross-border fintech product and team leadership.
Focus areas: white-label B2B platforms, KYC/risk architecture, third-party integrations,
and trading products — across digital wallets, C2C, centralized exchanges, and digital-bank
card programs.

Here is the path my career actually took:

Insurance sales → Sales → Administration → BD → BD Manager →
Deputy Operations Director → VP of Operations → General Manager → Product Manager → Product Lead

Not one step of it was planned. Every jump happened because someone was willing to give me
a hand — to hand me a seat I was not yet qualified for, and then wait for me to grow into it.

I have never scored above 400 on the TOEIC. I now lead a cross-border development team.

I am putting my experience into public skills because the people who helped me back then
never charged me for it either. If you are standing in front of some seat thinking "I'm
probably not qualified for this" — I hope this helps.

PM ability correlates with experience. The more you do, the more you come to know what
baseline sense looks like in each domain.

---

## License

[MIT](LICENSE) — use it, modify it, sell it, just keep the copyright notice.
If it helped, a star or a credit is the best kind of feedback.
