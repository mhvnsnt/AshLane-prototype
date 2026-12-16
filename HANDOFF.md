# HANDOFF — AshLane-prototype

**Last updated: 2026-11-22 (America/New_York).**
**Repo:** `mhvnsnt/AshLane-prototype` (PUBLIC), default branch `main`.
**Purpose of this file:** any agent that picks up work here reads this FIRST, then the linked docs. It states what we've done, where we're at, and what we're working toward — so the owner can say "go to this repo, pick up the work" and you just know. Update this file in the same PR whenever the state changes (add, don't delete).

## 1. What this repo is

**RETIRED — reference only. Do not build on it.** README: "RETIRED PROTOTYPE — active development moved to mhvnsnt/AshLanev2. This repo is kept for reference only. Do not build on it." Repo description: "RETIRED prototype — active development moved to mhvnsnt/AshLanev2. Kept for reference only."

This was the original AshLane prototype. It was renamed to AshLane-prototype to avoid confusion with the active game. Reference material worth keeping was pulled into AshLanev2 (see `docs/prototype-imports/` there). Nothing was deleted from this repo.

What is in here: the original prototype (`src/`, `server/`, `public/`, `assets/`, `attachments/`, `artifacts/`, `screenshots/`, `shots/`, `tools/`, `migrations/`), `WHERE.md`, `README.md`, and the agent working docs (`AGENTS.md`, `WORKING-METHOD.md`). ~103 MB on disk. Created 2026-10-04. **Zero open PRs — the only repo in this batch with none.**

## 2. Where we're at

### DONE
- **Prototype built and retired (created 2026-10-04).** The original AshLane prototype, ~103 MB.
- **Retirement recorded.** README + description both state the retirement and point at AshLanev2. The rename (to avoid confusion with the active game) is done.
- **Reference material imported to AshLanev2.** Worth-keeping material was pulled into AshLanev2 (`docs/prototype-imports/` there). Nothing was deleted from this repo.
- **Anti-clobber laws merged (2026-10-17, PR #6).** The owner laws from the DXMMII 54k-file wipe, merged to main.
- **Working method statement (2026-10-27).** "Add working method statement" — the last commit on main.

### IN PROGRESS
- **Nothing.** Zero open PRs, zero open work. This repo is done in the sense that matters: retired, preserved, pointed at its successor.

### BLOCKED
- **Nothing is blocked — the repo is retired.** The only thing that could go wrong here is someone building on it by mistake. This HANDOFF.md exists so that doesn't happen.

## 3. What we're working toward

**The goal: keep AshLane-prototype exactly as it is — a preserved reference for the original AshLane prototype.** It is not a live line, not a backup to restore from, not a place to land new work. Its successor is `mhvnsnt/AshLanev2` (~2 GB, active), and the owner record notes that Realist's model comes from Ash Lane — so this prototype's contents may still be referenced, but they are referenced, not built on.

**The bar for done here:** this HANDOFF.md landed, the README's retirement notice still true, and nothing deleted, overwritten, or added. If anyone ever needs something from the prototype, it gets pulled into AshLanev2 the way the earlier imports were — not built here.

## 4. Standing rules that apply here

- **Branch → PR → merge, always.** Never push to main directly. Add-only, zero-conflict PRs, no force pushes. (This applies even to a retired repo — especially to a retired repo.)
- **Do not build on this repo.** The README says so. New work goes to `mhvnsnt/AshLanev2`.
- **Checkpoint-and-save law:** CHECKPOINT.md first, update after every step; the repo is the save; resume, never restart.
- **No-temp-storage law:** nothing in /tmp or any wipeable location, ever. Everything goes straight into the repo or a durable folder the second it exists.
- **Real-source-only:** every part comes from the actual source code and files, wired up fully. No hand-tooled lookalikes, no fake panels.
- **Never delete game files.** Game files (ISOs, ROMs, game archives, teardown source) are never auto-deleted. They come off local disk only after 100% hash/size-verified storage on GitHub OR TeraBox, retrievability proven, and the deletion logged. Nothing was deleted from this repo during retirement, and nothing gets deleted now.
- **No-gaps / solve-it law:** a gap or block is never the end of the work — route-switch until it's done or every reasonable route is exhausted with exact errors recorded.
- **Never kill in-progress work.** Never delete another lane's work without the standing verification rules.
- **Anti-clobber laws apply here** (merged PR #6, 2026-10-17) — they exist because a 54k-file wipe happened once. Read them in `docs/` before touching anything bulk.

## 5. Key files and paths

| What | Where |
|---|---|
| README (retirement notice) | `README.md` |
| Where things are | `WHERE.md` |
| Prototype source | `src/` |
| Server | `server/` |
| Assets / shots | `assets/`, `attachments/`, `artifacts/`, `screenshots/`, `shots/` |
| Agent working docs | `AGENTS.md`, `WORKING-METHOD.md` |
| Docs (incl. owner laws) | `docs/` |
| App config | `package.json`, `vite.config.ts`, `tsconfig.json`, `vercel.json` |
| The active game | `mhvnsnt/AshLanev2` (reference imports in `docs/prototype-imports/` there) |
| Open work | None — zero open PRs |

## 6. Open decisions needing the owner

- **None.** The retirement is decided, recorded, and complete. The only question that could ever arise is whether something else from the prototype needs importing into AshLanev2 — and that is a question for the AshLanev2 lane, not this repo.

## 7. How to pick up

1. Read this HANDOFF.md first, then `README.md` — it tells you this repo is retired.
2. Do not build here. If you need something from the prototype, go to `mhvnsnt/AshLanev2` and check `docs/prototype-imports/` — if it isn't there, the import happens on the AshLanev2 side.
3. There are no open PRs. There is no next step except keeping this file current.
4. Land work branch → PR → merge, add-only — if any work ever lands here, it is docs-only.
5. Update this HANDOFF.md in the same PR when the state changes. Verify with your own eyes before claiming anything done.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->
