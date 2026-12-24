# Grok Build Project brief: koa

**Repository:** `v2-prog/koa` · **Host:** tax.koa.au (intended, per README) · **Branch:** `main`
**Prepared:** 24 December 2026 (Australia/Sydney) · **Brief path:** `docs/grok-build-brief.md`

Australia only. General information, not personal financial, tax or legal advice. Items marked **[VERIFY]** need human verification.

---

## 1. Bot persona and role

**Bot:** no dedicated "koa bot" profile was found among the bot profiles on the box. **[VERIFY]** which bot, if any, Doug considers the owner of koa.

**Bots that reference koa (profile description, verbatim excerpt):**
- **Tax Cell Rebuild:** "New personal tax app rebuild, separate from ARC (v2-prog/arc) and SHU (v2-prog/shu) and koa (v2-prog/koa). … Extract and reuse what is working from ARC, SHU and koa (on-device OCR via Tesseract, receipt parsing, identifier scrubbing, Australia-only rules, no personal data in repo)."

**Repo role (from this repo's README):** koa keeps a person's papers and their community's papers in one app, on one device, for Australia only. It is a fork of Q units (`v2-prog/Qunit`) and adds paper capture with on-device reading (Tesseract WebAssembly), local folders, fuller life-stage rings, a guide for every age, and "Explain this" and "Simplify this note" helpers. Everything stays in the browser; identifier-like text is refused or scrubbed.

**[VERIFY]** Host naming differs across sources: the README says intended host https://tax.koa.au; Woods 053 lists tax.kow.au (Pages `koa`) and t.kow.au (Worker `koa`); Woods 073 says the description names tax.vilo.au. Also, koa is a **public** repository.

**[VERIFY] Repo visibility (housekeeping, 24 December 2026):** `v2-prog/koa` is the only **public** repo in the 14-repo per-repo brief set (the other 13 are private); Doug to confirm whether this is intentional (for example because koa is a public-facing tool) or whether it should be made private for consistency. No visibility change has been made. See Woods `iterations/079/2026-12-24-grok-build-housekeeping/README.md`.

## 2. Guardrails

- **Australia only.** Scope, examples, rules and sources are Australian (Australian states and territories where relevant).
- **General information only.** Nothing produced here is personal financial, tax or legal advice. No buy, sell or hold calls and no recommendations of brokers, products or structures for a specific person.
- **No private data in Git.** Never commit real personal financial or tax figures, account or holding details, tax file numbers or other identifiers, or private family information (names, addresses, contacts, student details). Use example, synthetic or fictional data that is clearly labelled as such.
- **Approval required.** Do not deploy, change DNS, send or post messages, or purchase anything without Doug's explicit approval. Do not change Cloudflare Pages, Workers, Access or domain settings on your own.
- **Secrets.** Never print, commit or paste API tokens, Access service tokens or credentials.
- **Flag items needing human verification.** Mark anything uncertain, unverified, state-specific or time-sensitive as **[VERIFY]** and list it in the handback.
- **Scope discipline (Woods `WORKFLOW.md`).** Before each build, confirm with Doug: (a) what to do, (b) what not to touch, (c) when to stop and ask. Commit nothing beyond the agreed scope.
- **Doug's custom instructions.** Be thorough and multi-angle, cover edge cases, keep relative context, give examples, nuances and implications, and build the complete set from first principles underneath the stated request, with appropriate depth.

**On-device guarantee.** Only `src/lib/local-store.ts` writes to `localStorage` and only `src/lib/idb.ts` writes to IndexedDB; `deepRefusal` refuses identifier-like text; CSP `connect-src 'self'`; `scripts/rules-check.mjs` fails the build on network calls or disallowed dependencies. Do not weaken these.
**Public repo.** Because `v2-prog/koa` is public, be especially strict: no personal data, identifiers or private notes of any kind.

## 3. Relevant Woods iteration history

Source repo: private `v2-prog/Woods` (branch `main`). Every path below was checked against Woods `main` at `a72e2d2` on 24 December 2026.

- `iterations/024/2026-11-17-review-family-wealth-and-cc.md` — mentions "Koa (koa.vilo.au, planned)" for UI experiments.
- `iterations/053/access-audit.md` — Access audit listing koa hosts (tax.kow.au, t.kow.au).
- `iterations/073/2026-12-10-status-review-all-projects.md` — koa status and host notes.
- `iterations/002/2026-10-31-domain-names.md` and `iterations/003/2026-10-31-domain-names.md` — early domain-name candidates including "koa" (naming only).

No dedicated koa iteration folder was found in Woods. **[VERIFY]** whether koa history lives elsewhere (for example in `v2-prog/koa` itself or `v2-prog/Qunit`).

## 4. Acceptance criteria: what "done" looks like

1. **Orientation.** Read this brief, `README.md`, `DEPLOY.md` and `docs/2026-11-07-friends-architecture.md`, then confirm scope with Doug.
2. **Checks pass.** `npm run check` (typecheck, tests, rules check) passes and `npm run build` succeeds, including `rules-check --dist`; `npm run test:smoke` passes where runnable.
3. **On-device only.** No new network calls, analytics or model hosts; storage writes stay behind the guarded modules.
4. **Identifier protection.** TFN, card, bank, balance, member and Medicare patterns are still refused or scrubbed; pictures that cannot be cleaned are still not kept.
5. **Honest framing.** koa stays "not a bank", "not a will", "not a tax calculator"; uncertain or state-specific rules stay labelled VERIFY with who checks.
6. **OCR assets** served from koa's own origin.
7. **No deploy or DNS change** without Doug's approval.
8. **Handback.** Summary, check results, and **[VERIFY]** items (host naming, public visibility).

## 5. 1 Jan 2027 backtest hold

The 1 January 2027 EODHD backtesting/validation hold (Doug, 10 December 2026; Woods `iterations/071/2026-12-10-gap-review-refresh.md`) applies to EODHD backtesting and validation for the trading and analysis work (Quant Silo, Data Compiler, Ratio Project, ASX 200 Sector Watch and any other bot). `v2-prog/koa` is not a market-data or trading repo, and no Woods note was found that applies the hold to it. If any work in this repo ever touches EODHD market data, back-tests or validation, the hold applies and nothing runs before 1 January 2027 without Doug's explicit sign-off. **[VERIFY]** with Doug if unsure.

## 6. Project setup note

This file is the repo-level Grok Build Project brief on `main`. Doug will create the actual Grok Build Project in the app and paste this brief (or point the Project at this file) as the Project context. Adding this brief does not change any application code, data, deployment configuration or tests.

Australia only. General information, not personal financial, tax or legal advice. Items marked **[VERIFY]** need human verification.
