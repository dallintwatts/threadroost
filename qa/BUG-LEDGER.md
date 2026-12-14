# Bug ledger

Ids in test titles point here. Entries through TR-TPL-12 are summarized in CHANGELOG.md. TR-CI-5, TR-SEC-3 and the two October gaps are closed out at the end of this file.

## TR-TPL-13

Seen: 2026-10-26 on a clean account (Proud of Us USA). Add https://x.ai/bot/y8jcsoZFQCZDHcQ8eaUPN, then yes to the install question.

Root cause: `bot/skills/threadroost-getting-started/SKILL.md` created `courier-inbox` and `threadroost-catchup` and told the bot to open with "Installed." and "Please approve both routine cards." Approving those cards turns the routines on, so the install yes enabled them and catch-up fired every 10 minutes. `bot/template-getting-started.md` said to follow that skill starting with "Installed." The TRPIN rule re-hashed the download and did not require the three skill names and the checksum result in chat. `bot/courier-inbox-routine.md` also said to ask for approval at creation time.

Fix: The install reply names threadroost-intake, threadroost-courier-inbox and threadroost-getting-started and says checksums matched, or the existing failure sentence after one retry. The bot still creates both routines if they are missing, and leaves them paused. It does not ask the owner to approve or turn on routine cards in that reply. The install yes does not enable them. The only question in that reply is the deploy question. Routines turn on at getting-started step 3 (the webhook step, including the already-deployed path): the bot asks the owner to approve both routine cards and waits until both are on. That is the first time either routine may run, so a brand-new unused bot does not run catch-up every 10 minutes.

The TRPIN rule is at the 300-character cap, so "Never retype" stays in the description and the first-run copy. The rule still downloads to a temp file and moves it only after the byte and sha256 checks.

Test: `worker/test/docs.test.mjs` "TR-TPL-13". It fails on the old "Installed." opener and on "Please approve both routine cards" in the install step.

Re-pin: memories point at `4a643d1399db2504b6e59eb93155b18622b47a97` (#28). Paste the six memory blocks, `bot/template-description.md`, and `bot/template-getting-started.md` into the template. Do not publish the marketplace template from an agent.

## TR-DOC-3 · the setup helper copy box could build a broken connector URL (2026-12-04, PR #30, merged ef61cd1)
- **Symptom:** the setup helper copy box could build broken connector URLs like `…/mcp?from=email/mcp`, `/health/mcp` and `http://` URLs. Typing `https://name.sub.workers.dev/mcp?from=email` produced `https://name.sub.workers.dev/mcp?from=email/mcp`. A path such as `/health` became `/health/mcp`. An `http://` address was copied as `http://…/mcp` while the page also said to use https.
- **Root cause:** the field always appended `/mcp`, including when the address was not a bare https origin.
- **Fix:** PR #30 (merged 2026-12-04 as `ef61cd1`). The helper now drops a query string or hash before checking the address. If the address is `http`, or it still has a path other than `/mcp`, the copy box stays on the placeholder and the existing error stays visible. A normal `https://<worker>.<subdomain>.workers.dev` address, with or without a trailing `/mcp`, still becomes `…/mcp`.
- **Regression test:** `worker/test/docs.test.mjs` "TR-DOC-3: the setup helper only puts a valid connector URL in the copy box", included in `npm run test:setup`. PR #30 body: `test:setup` 31/0, `npm test` 77/0.
- **Status:** fixed

## Open items closed out (2026-12-14)

Re-checked every item still shown as open or waiting in the working ledger. Evidence is from `main` at 9870156 and the live Worker, with no secrets read.

## TR-CI-5 · INSTALL step 1 showed the placeholder `<BOT_TEMPLATE_URL>` (found 2026-10-15, closed 2026-10-16)
- **Symptom:** a stranger following INSTALL step 1 had no template link to open, so the bot side could not be set up.
- **Root cause:** the bot template was not published yet, so the docs could not name a real link.
- **Fix:** PR #18 (merged 2026-10-16, TR-TPL-5) links https://x.ai/bot/y8jcsoZFQCZDHcQ8eaUPN in INSTALL, README and the setup helper page.
- **Test:** `worker/test/docs.test.mjs` "TR-TPL-5" fails if the placeholder comes back or the link is missing. Re-checked on 2026-12-14: no `<BOT_TEMPLATE_URL>` anywhere in the repo, and `npm run test:setup` passes 31/0.
- **Status:** fixed. The earlier "OPEN" note in the working ledger was stale.

## TR-SEC-3 · the pull token was all-or-nothing (found 2026-10-15, closed 2026-10-15)
- **Symptom:** one bearer token opened every `/api/*` route, admin routes included, and every bot on the box could read it.
- **Root cause:** the Worker had a single secret (`COURIER_PULL_TOKEN`) for every route.
- **Fix:** PR #7 (merged 2026-10-15) adds an optional `COURIER_ADMIN_TOKEN`. With it set, the pull token can only list, read and ack handoffs and read the alert. Every other `/api/*` route answers 403 `admin_token_required`. Deployed to the live Worker 2026-10-15 with both tokens rotated in the same version.
- **Test:** `worker/test/tokensplit.test.mjs` and `worker/test/capabilities.test.mjs`. `npm test` passes 77/0 on 2026-12-14.
- **Live check:** `GET /health` on 2026-12-14 reports version 1.2.2 and `admin_token_split: true`.
- **Status:** fixed and live. One owner-only item remains outside the repo: keep the admin token in the owner's password manager, not on the box.

## TR-TPL-14 · October gap: INSTALL named a routine the getting-started skill did not create (re-checked 2026-12-14)
- **Symptom (reported in October):** INSTALL said the template adds `courier-inbox` and `threadroost-catchup`, but templates carry no routines and the skill only ensured `courier-inbox`.
- **Root cause:** the wording predated TR-TPL-1 and TR-TPL-13.
- **Fix (already on main):** INSTALL step 2 and README now say the bot creates both routines itself, paused, after the install yes. `bot/skills/threadroost-getting-started/SKILL.md` creates both if missing and leaves them paused (TR-TPL-1, TR-TPL-4, TR-TPL-13).
- **Test:** `worker/test/docs.test.mjs` "TR-TPL-1" and "TR-TPL-13". Both pass on main.
- **Status:** fixed. No new change needed.

## TR-TPL-15 · October gap: the intake skill downloaded its script from GitHub (re-checked 2026-12-14)
- **Symptom (reported in October):** a new install of the intake skill failed without GitHub access.
- **Root cause:** a slim stopgap skill, kept only until TR-SIZE-1 freed room under the 24,000-byte cap.
- **Fix (already on main):** `bot/skills/threadroost-intake/SKILL.md` is the built version with `intake.py` inside it (22,428 bytes, intake sha256 cd5b41be6d1296fc7fc825e8d83f234584af7d753994597b47c3115c86c5e7d6). It holds no download command. The live skill file and the repo file are byte-identical (sha256 8fffd55d…ac54). Only the template bootstrap memories download skills from GitHub, on purpose, because Grok Bot template import drops skills (TR-TPL-6).
- **Test:** `worker/test/loop.test.mjs` "TR-BUG-30" installs from the skill text alone and files a handoff. `python3 bot/build-skill.py --check` passes.
- **Status:** fixed. No new change needed.

