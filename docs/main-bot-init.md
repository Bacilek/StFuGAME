# INIT: "Main Polite Helper" – a tiny S&F bot for ONE main character

> Handover document for a NEW project, written 2026-11-27 from the experience of the StFuGAME project (12 bot characters,
> ~7 weeks of live runs). Move this file into the new repository (e.g. as `docs/init.md`, and condense the "Rules" part
> into its `CLAUDE.md`). Nothing here is implemented yet. Everything marked ✅ was verified live in StFuGAME, ⏳ is
> unverified / a guess, ❓ is a question for the user that must be answered (and recorded) before building that part.
> The user does not know Rust (knows C#, comparisons welcome). Communicate with the user in Czech; code, docs, commit
> messages in English.

---------------------------------------------------------------------------------------------------------------------

## 1. What the user wants (verbatim intent)

The user plays his MAIN character by hand and wants only a small helper beside him. NOT a full bot. By hand (the helper
must NEVER touch these): shopping, expeditions (Tavern), Dungeons, buying attributes with gold, Fortress/Underworld
upgrades, pet attacks.

The helper does exactly four things:

1. **Collect the Fortress Academy XP** – not every 10 minutes; only when the stock is about half full (or about to fill
   up), so nothing is wasted. (Details §6.)
2. **Fill the Scrapbook as efficiently as possible** (the Library of Meticulousness gives an XP + attribute bonus).
   The old bot's scrapbook hunting was weak – on the user's own main, hand-played attacks moved the percentage far
   faster than the bot did on any of the 12 characters. The new one must search MANY more players in the Hall of Fame
   and attack the ones that wear the most items we do not have yet. (Details §7 – the most important part.)
3. **Sign up for guild fights automatically** (attack, defense, raid). (Details §8.)
4. **Stop everything the moment the user logs into the game himself**, so the bot never kicks him out of his session.
   (Details §5 – the hardest, most important constraint. Design it FIRST.)

Non-goals: no Tavern, no shops, no Dungeons, no Arena XP wins unless the user later asks, no inventory handling, no
gold spending of any kind, no pets, no Underworld.

---------------------------------------------------------------------------------------------------------------------

## 2. Hard rules (copy into the new CLAUDE.md)

- **NEVER spend mushrooms.** Not even "by accident through a default parameter". Everything goes through ONE chokepoint
  (`safe::send`, §4) with a command WHITELIST and a mushroom WATCHDOG (a decrease of the mushroom count → stop the app and
  show a dialog). Add a command to the whitelist only after verifying it costs no mushrooms. Never allow anything
  with `Mushroom` in its name, `BuyBeer`, `TimeSkip::Mushroom`, `GambleMushrooms`, `use_mushroom: true`.
- **Never read `.env`.** Credentials only from `.env` (`SF_USER`, `SF_PASS`, `SF_CHARACTER`, optional `SF_SERVER`), never log
  them, never commit them. `.env` is in `.gitignore` from the very first commit.
- **Fight only OFF cooldown.** The server ignores `use_mushroom: false`: a fight on cooldown silently costs a mushroom
  (✅ learned the hard way). Guard: after our own fight, the next one only with a NEW cooldown time received from the
  server that lies later than our fight (see `safe::cooldown_free` in StFuGAME).
- **Human-like pacing**: random 2.5–7 s pause before every command, never spam. A hard 60 s timeout on every HTTP request
  (sf-api's client has none, a hung request froze a character for 30 min once ✅).
- **Yield to the user** (§5) beats every other rule except the mushroom rule.
- Add each feature separately, let the user test it (use a second account for tests; the user has test characters).
- After every change: commit (English message) + push. Keep docs current (`docs/status.md` handover, per-feature docs
  with a "Verification status" table). The user may `/clear` at any moment.
- Whenever unsure about a decision: ask the user, write the answer to `docs/precedents.md`, follow it later.

---------------------------------------------------------------------------------------------------------------------

## 3. Technology (what worked)

- Rust, crate **`sf-api` (0.4.4 in StFuGAME; check crates.io for a newer one first)**, `tokio`, `dotenvy`, `serde_json`, `chrono`.
  Reference implementation of API usage: github.com/tjira/rsfb (do not copy, only look).
- Windows 11 desktop. Small tray icon (`tray-icon` crate) with: Pause/Resume, "I'm playing for 2 h", Open log, Exit.
  A window is optional – the old project has a tao+wry window; for ONE character a tray menu + log file is enough.
  Release build has no console (`#![windows_subsystem = "windows"]`), single-instance guard (named mutex).
- Do not run `cargo run` while the tray build runs (single instance); a release build needs the app exited (locked exe).
- After work, `cargo clean --profile dev` (user preference, saves disk); never touch `target/release` of a running app.
- Per-feature state that must survive restarts goes to small JSON files in a local, gitignored `data/` folder.
- Suggested layout:

| File | Role |
|---|---|
| `main.rs` | start, single instance, tokio runtime, tray, the scheduler loop |
| `safe.rs` | the ONLY path to the server: whitelist, cooldown guard, mushroom watchdog, pacing, timeout |
| `session.rs` | copy of sf-api `SimpleSession` plus `send_raw` (raw response keys that sf-api ignores) and a request timeout |
| `presence.rs` | "is the user playing?" detection + backoff (§5) |
| `scheduler.rs` | decides WHEN a visit (login) is worth it (§5.3) |
| `academy.rs` | Fortress XP collection (§6) |
| `guild_battles.rs` | guild fight sign-up (§8) |
| `scrapbook.rs` | bitmask decoding, missing-item maths (port from StFuGAME, §7.1) |
| `crawler.rs` + `cache.rs` | Hall of Fame crawling, player cache on disk (§7.3) |
| `hunter.rs` | picks a target from the cache, re-checks, fights, measures the gain (§7.4) |
| `report.rs` | `report!` macro = println + timestamped line in `logs/progress.log` (keep last ~100) + an uncapped journal |

---------------------------------------------------------------------------------------------------------------------

## 4. Pitfalls of sf-api and the server (all ✅ from live runs)

- **Stale state:** sf-api updates parts of the state only when the server sends them. After a game command send
  `Update` and decide only on the fresh state.
- **Session / login:** the character is logged in via the S&F account (SSO). The server invalidates a session after
  roughly 7–10 min in our multi-character setup (⏳ not known whether that also happens with ONE character – measure it,
  §5.1) and whenever the same character logs in somewhere else (browser/client). Error text `sessionid invalid`. sf-api
  has `SimpleSession` for the S&F-account login; character-name login is also possible (⏳ not tried by us).
- **The login itself can kick the user** if he is playing the same character (docs/controls.md: "otherwise you fight over
  the session"). So every bot login is potentially an intrusion → see §5.
- **Fights have no duration**: the server resolves them instantly, the response carries `gs.last_fight`.
- **Server values beat the FAQ**; a "mirror image" in Dungeons is a level-0 warrior in sf-api (irrelevant here).
- Fights from the Hall of Fame (`Command::Fight { name, use_mushroom: false }` by player NAME) share the Arena
  cooldown (≈10 min) but do NOT count toward the 10 daily Arena XP wins (✅ user). Hunts fight in the same cooldown as the
  Arena, so anything else that fights competes with them.
- `Command::HallOfFamePage { page }` returns a page of ~51 players (name, rank, level, honor, class, guild);
  rank → page: `page = (rank - 26) / 51`. `gs.hall_of_fames.players_total` = size of the whole Hall of Fame (needs one page
  request first when it is 0). Players are ordered by honor/rank, NOT by power.
- `Command::ViewPlayer { ident: name }` → `gs.lookup.lookup_name(name)` gives the full `OtherPlayer`: level, class,
  attributes, rank, honor, **`equipment`** (worn items). One request per player: this is the expensive call (rate budget!).
- `Command::ViewScrapbook` (read-only) → `gs.character.scrapbook` (a `ScrapBook { items: HashSet<EquipmentIdent>, monster }`).
- Items have `equipment_ident()` = `EquipmentIdent { class, typ, model_id, color }`; the scrapbook is keyed by it.

---------------------------------------------------------------------------------------------------------------------

## 5. "Never kick the user" – the core design problem

### 5.1 Facts and unknowns
- ✅ One character = one live session. Whoever logs in last wins; the other gets `sessionid invalid`.
- ✅ Bot → user direction: if the bot logs in while the user is playing, the user is thrown out. That is exactly what
  the user does not want. So **a bot login is an intrusion unless we know the user is not playing**.
- ✅ User → bot direction is harmless: the bot just receives `sessionid invalid` and can stop.
- ⏳ Cannot be known from the server side whether the user is online without logging in. (No presence API found.)
- ❓ Where does the user play: PC browser (which one?), Steam client, a phone, an emulator? Phone play cannot be seen
  from the PC at all. ANSWER THIS FIRST; the whole presence design depends on it.
- ⏳ **Phase-0 experiments (do these before building anything else, log results in `docs/session.md`):**
  1. Log in the main and send a harmless `Update` every 60 s: does the session die on its own, and when?
  2. Same, then log in from the browser by hand: confirm the bot gets `sessionid invalid` and the browser is NOT kicked
     the next time the bot only reads.
  3. With the user in the browser, let the bot log in: confirm the browser is kicked (and how: popup? logout?).
  4. Is a plain character-credential login (not SSO) different? (Probably the same session slot.)

### 5.2 Layers of protection (use ALL; any single layer saying "user may be here" blocks the login)
1. **Visit model instead of a permanent session.** The bot is NOT logged in all day. A "visit" = login → do what is due
   (collect XP, sign up, 1–N scrapbook fights) → stop sending and drop the session (do not keep it alive). A permanent
   session would make the user's own login kick the bot constantly and make the bot's reconnects kick the user.
   Visits are rare: the scheduler (§5.3) logs in only when something is actually due.
2. **Client/process detection (Windows, `windows`/`sysinfo` crates):** before a login check (a) running processes of the
   game client the user uses (Steam `sfgame`, the emulator, …) and (b) top-level window titles / the active browser tab
   title containing "Shakes & Fidget" / "SFGame" (browser tab titles are in the window title, e.g. via `EnumWindows` +
   `GetWindowTextW`). If found → no login. ❓ confirm the actual titles with the user.
3. **Recent-input guard (`GetLastInputInfo`):** if the user touched mouse/keyboard in the last N min (default 5) AND a
   game window/tab exists → no login. If there is no game window at all, being active on the PC says nothing → allow.
4. **Manual override:** tray item "I'm playing" = no logins for 2 h (auto-expiring, so he cannot forget it), plus a plain
   Pause/Resume. A hotkey is a nice-to-have. This is also the only protection against phone play.
5. **Quiet hours** in a config file (e.g. no visits 18:00–23:00 on weekdays – ❓ ask the user for his playing hours).
6. **Mid-visit abort:** every response is checked; `sessionid invalid` / any session error during a visit = the user came
   in → abort the visit IMMEDIATELY, do NOT relog, set `user_present_until = now + backoff`.
7. **Backoff after any ejection:** 30 min, then 1 h, 2 h, 4 h (reset after a quiet day). The first login after the
   backoff additionally requires layers 2–5 to be clear.
8. Optional ⏳: a heartbeat-free "polite" check right before login – `Update` is itself a request on the session, so
   the check IS the login. There is no polite pre-check; that is why layers 2–5 matter.

### 5.3 The scheduler: when is a visit worth it?
Never poll on a fixed timer. Compute the next moment something is due and wake exactly then (StFuGAME has this idea in
`schedule::next`); everything below must be known from the LAST visit's state, stored on disk, so no login is needed to
decide whether a login is needed:
- **Academy XP:** store `per_hour`, `limit`, `last_collectable` and its timestamp (§6) → due at ~50 % of limit (and
  never later than ~45 min before full). The XP stock fills over many hours, so this means a handful of visits a day.
- **Guild battles:** due shortly before the next known battle time (stored from the last visit), plus one routine visit
  per ~2–3 h to see newly announced battles (❓ battle schedule and how far ahead the leader announces: see §8).
- **Scrapbook hunt:** due when the Arena cooldown is over and the hunter has a good cached target (§7). This is the
  most frequent reason to log in – batch it: one visit = several fights back to back only if the user said it is OK
  (each fight waits ~10 min of cooldown, so a visit with one fight is the realistic unit; or stay logged in for the
  cooldown period while the presence checks keep passing every minute – ❓ ask which the user prefers).
  Cap the hunts per day (config) so the user keeps control.

---------------------------------------------------------------------------------------------------------------------

## 6. Fortress Academy XP collection

✅ How StFuGAME does it (`src/fortress.rs`): `gs.fortress.resources[Resource::Experience]` with `.production`:
`per_hour`, `limit`, `last_collectable` (+ the time it was updated). Collectable now =
`min(limit, last_collectable + per_hour * hours_since_update)`. Command: `Command::FortressGather { resource: Experience }`
(free, whitelisted, never needs mushrooms).
- Collect when collectable ≥ 50 % of `limit` (`COLLECT_SHARE_PCT`) or when it fills within 45 min (`FULL_SOON_MIN`).
  Minutes to full = `(limit - collectable) * 60 / per_hour`.
- **A full stock STOPS producing** (user: "XP must never overflow"). The XP storage of the Academy is not shared with wood/stone.
- The Academy's XP is the only resource the helper touches (wood/stone are the user's business; he uses them for upgrades).
- Verification: the log line `[fortress] Collecting Experience (about N of LIMIT)`; compare the character's XP before/after.
- ❓ The user wants "when about half full" – confirm 50 % and whether he prefers a different threshold; a stock that is
  half full is also the moment a visit is cheap to justify.
- Does the XP count immediately toward a level-up? ⏳ (should, verify once.)

---------------------------------------------------------------------------------------------------------------------

## 7. Scrapbook – the big one (design from lessons learned)

### 7.1 Data model ✅ (port `src/scrapbook.rs` from StFuGAME)
- `Command::ViewScrapbook` → bitmask (URL-safe base64): bit 1..=800 = monsters ("bestiary", seen by fighting them in
  Dungeons/Tower – the user does these himself), bit 801..4224 = items. sf-api keeps its position table private, so StFuGAME
  repeats it. sf-api's table maps 36 positions (talisman models 50–74 twice, some weapons) onto idents that already exist
  → **3358 distinct item idents** (539 accessories, 749 weapons/shields, the rest armor).
- **The game's percentage = (owned items + seen monsters) / 2506** ✅ (fitted from 2-decimal profile values of four
  characters; the user's main showed 27.37 % = 686/2506). Per-category percentages in the profile do not reproduce –
  display only the total, and compare only with ourselves.
- An item enters the scrapbook by owning it ONCE, or by **beating a player who wears it** ✅ (user, and confirmed: a win vs
  a player wearing ~10 items gave +5 – i.e. only the items we lacked).
- `missing_on(equipment, scrapbook)` = how many of an opponent's worn idents we lack. Equipment of other classes counts,
  those are exactly the items we can never find ourselves.

### 7.2 What went wrong in StFuGAME (so do NOT repeat it)
From `hunts.log` of 12 characters, 2026-10-14..27: 2431 scrapbook hunts, **2399 (98.7 %) found no opponent**, 52 fights
(all won, +129 items, 2.5 per win, best +12). Causes:
1. Search walked from the BOTTOM of the Hall of Fame upwards looking at the "weakest by honor" – level-1-ish players wearing
   starter gear that we own already.
2. Candidates had to be "clearly weaker" (power ≤ 0.6 → 0.8 × ours, plus a level cap in most hunts) – a tiny pool.
3. Only 6 players per page were inspected, ~10–20 pages, and a search ran at most once per 30 min, then the whole result
   was thrown away (nothing cached).
4. The hunt only ran when ALL other fight duties were done (free time), so it hardly ran at all.
5. A human sees the item list of a player in the HoF, thinks "he has legendary X", and attacks THAT player. The bot picked
   by power/honor, not by what the player wears. The user's hand-play beat the bot for exactly this reason.

### 7.3 New design: crawl first, cache, then hunt
**Principle: separate FINDING targets (many cheap-ish `ViewPlayer` calls, spread out over time, cached on disk) from
FIGHTING (one fight per Arena cooldown, using the best cached target).**

*Crawler* (runs inside visits, throttled, interruptible by every presence layer):
- Sample the Hall of Fame across the WHOLE rank range from "just below our rank" down to the bottom, not only the bottom.
  Stratify by LEVEL (players at each level wear shop/dungeon gear of that level bracket; different brackets = different
  `model_id`s) and by CLASS (other classes' items are the ones we lack; prefer pages/players of classes where our missing
  list is largest). ❓ ask the user his level, class, rank and total scrapbook %; with a high-level main almost the whole
  Hall of Fame is "weaker", so the pool is huge.
- Pages give name/class/level/honor/guild only → a `ViewPlayer` is needed to see gear. Pre-score from the list to spend
  fewer calls: level close to ours (more varied/higher-tier gear), class with many missing items, honor not tiny, not a
  player we already harvested recently. Randomise so we do not rescan the same pages.
- Budget: ~600 `ViewPlayer`/h at the 2.5–7 s pacing. Config: max N views per visit and per day. Prefer many short visits
  of useful size over one long visit. ⏳ Find out whether the server rate-limits `ViewPlayer`; none seen so far.
- **Cache** (`data/players.json`): per player name: `{level, class, rank, honor, equipment idents, seen_at, harvested_gear_hash}`.
  Entries expire after ~3–7 days (gear changes). Keep the global "missing set" (3358 − owned) and recompute each target's
  `gain = |wears ∩ missing|` lazily whenever the scrapbook changes.
- A "monster" gain is NOT available from players; skip.

*Hunter* (one fight per free cooldown, only when the presence checks pass):
1. Take cached candidates sorted by `gain` desc (tie → higher win chance). Require gain ≥ `MIN_GAIN` (start at 3, tune
   with data: 52 fights gave 2.5 avg in the old weak search, so a good search should reach 4–8).
2. **Refresh right before the fight**: `ViewPlayer` the target again – gear may have changed, he may have been
   promoted out of reach. Recompute gain and win chance; if gain dropped below the threshold, drop him and take the next.
3. **Win chance matters, a loss gives NOTHING for the scrapbook** (and costs honor; ❓ ask how much the user cares about
   his rank/honor, since losses lower it). Start with StFuGAME's cheap power formula
   (`arena::power`: 100 % main attribute + 80 % CON + 27 % LCK + 2 % secondary attributes; port from `src/arena.rs`,
   `SIDE_WEIGHT`, `total()`), require `power(opp) ≤ ratio × ours` (ratio 0.8 was used for scrapbook hunts), and ⏳ upgrade
   to the real fight simulation (`src/arena.rs` has "simulated win chance" used by the Arena; reuse it for a real
   probability, then fight only when ≥ ~85 %). Log predicted vs. actual to calibrate.
4. `Command::Fight { name, use_mushroom: false }` – only if `safe::cooldown_free` says the cooldown is over. NEVER with
   mushrooms.
5. After the fight: `ViewScrapbook` + `Update`; log `before → after` items, the target, predicted gain vs actual. Mark the
   target `harvested` with his gear hash (so we do not fight him again for nothing; re-eligible only if his gear changed).
6. Journal every attempt in an uncapped file (`logs/hunts.log`), this was the best debugging tool in StFuGAME:
   `vs <name> | win/loss | predicted gain | scrapbook A -> B`, and "no candidate" lines with the reason (too strong /
   no missing item / cache empty) – StFuGAME did not log the reason and regretted it.

*Alternative sources of items worth a look (⏳ unproven):*
- Guild members of other guilds via `ViewGuild` / the guild's member list (fewer calls to find well-geared players);
  friends; players around our own rank ± some pages (similar gear tier but different classes).
- Arena: the 3 offered opponents are visible by `ViewPlayer` anyway – if the user ever wants the 10 daily XP wins done
  by the helper, pick among the 3 the one that is weak enough AND wears the most missing items (free scrapbook bonus).
  ❓ not wanted unless the user says so.

*Metrics to watch* (dashboard line in the log is enough): scrapbook % per day, items gained per fight, share of searches
without a candidate, `ViewPlayer` calls per gained item, win rate.

---------------------------------------------------------------------------------------------------------------------

## 8. Guild fights: automatic sign-up

✅ From StFuGAME (`src/guild.rs` `battles`, docs/guild.md):
- `gs.guild.attacking` / `gs.guild.defending` hold a planned battle (attacks include raids, `is_raid`); our own member entry
  shows whether we already joined (`battles_joined`).
- If a future battle exists and we are not joined: `Command::GuildJoinAttack` / `Command::GuildJoinDefense` (free,
  whitelisted). Sign up for each battle (kind + time) only ONCE per run in case the command toggles.
- `battles_joined`: sf-api reads value % 100; the raw value is 3 digits (`010`/`100`/`000`) and a raid sign-up may not
  appear → keep a local memory of what we signed up for (persist it to disk, our visits are short).
- Error `not 24 hours member` right after joining a guild → retry after 4 h (not hourly, it does not change before 24 h).
- ⏳ Unverified in StFuGAME: whether a normal `Update` refreshes the planned battles or a `Poll`/guild view is needed – test
  in phase 0 and record. ❓ When are attacks/defenses/raids scheduled and how long before the fight does the leader set
  them? (Determines the visit schedule: a visit right before the latest sign-up deadline is enough; the sign-up must happen
  before the battle starts.) ❓ Does the user want to be signed up for EVERYTHING (raids included)? Default: yes, as StFuGAME.
- Do NOT touch guild joining/leaving/skills – the user manages his guild (the old bot had a whole guild-switching module
  that is explicitly NOT wanted here).

---------------------------------------------------------------------------------------------------------------------

## 9. Safety chokepoint (`safe.rs`) – what to copy

- `send(session, cmd)`: (1) refuse any command not in `is_allowed`; (2) cooldown guards for `Fight`; (3) random 2.5–7 s
  pause; (4) 60 s timeout; (5) after the response compare the mushroom count with the previous one: any decrease →
  `process::exit(2)` + message box (the old allowance mechanism for narrow exceptions is NOT needed: allowance 0 always).
- Initial whitelist (everything else refused): `Update`, `ViewPlayer`, `ViewScrapbook`, `HallOfFamePage`, `FortressGather`
  (Experience only), `Fight { use_mushroom: false }` (off cooldown, name = a Hall-of-Fame target), `GuildJoinAttack`,
  `GuildJoinDefense`, plus whatever login needs. Unit-test the whitelist (a test per forbidden command family, like
  StFuGAME's tests that pin `mushrooms: 1` variants as forbidden).
- `send_raw` (our `session.rs`) for keys sf-api ignores (needed to read raw responses of captured commands).
- Unknown/unmapped server data must never stop the bot: log it and continue.

---------------------------------------------------------------------------------------------------------------------

## 10. Build plan (each step separately, tested by the user on a test account first)

0. **Experiments** (§5.1) + answers to the ❓ questions below → `docs/session.md`, `docs/precedents.md`.
1. Skeleton: `.env` loading (never print), single instance, tray (Pause / I'm playing 2 h / Open log / Exit), logging,
   `session.rs` with timeout, `safe.rs` with whitelist + watchdog + tests. Login → `Update` → logout; log the state.
2. `presence.rs` + `scheduler.rs` (no features yet, just "would I log in now? why/why not" lines in the log for a couple
   of days so the user can judge the detection WITHOUT the bot ever logging in = dry-run mode, a config flag).
3. Academy XP collection (smallest feature, validates the visit model end to end).
4. Guild fight sign-up.
5. Scrapbook: port `scrapbook.rs`, add the cache + crawler in dry-run (crawl only, no fights) and let the user look at
   the "top 20 targets by gain" in the log; only then enable fights with a low daily cap.
6. Tune: thresholds, win-chance model, schedule; update docs after every step.

---------------------------------------------------------------------------------------------------------------------

## 11. Open questions for the user (ask, then record in `docs/precedents.md`)

1. Where do you play the main (browser name / Steam / phone)? How can the PC see it (process, window title)?
2. Your playing hours (quiet hours)? Should "I'm playing" default to 2 h?
3. Main's class, level, rank, scrapbook % now, and how many fights per day may the helper do?
4. Do you mind lost fights (honor/rank loss)? Minimum win probability? Prefer not to fight players in your own guild/friends?
5. Visit style for hunting: one fight per login, or stay logged in across several cooldowns while presence checks pass?
6. Academy: collect at 50 % of the limit OK? Anything else in the Fortress you want collected (wood/stone: no)?
7. Guild: sign up for attacks, defenses AND raids? Ever skip one?
8. The 10 daily Arena XP wins: do them yourself (default) or let the helper do them with scrapbook-aware opponent choice?
9. Does your main have the Belt enchant "Thirsty Wanderer" or anything else the helper should know about? (Probably not
   relevant; the Tavern is yours.)

---------------------------------------------------------------------------------------------------------------------

## 12. Reference: where the old code lives (StFuGAME repo)

`src/safe.rs` (chokepoint), `src/session.rs` (`send_raw`, timeout), `src/scrapbook.rs` (bitmask, `missing_on`, `GAME_TOTAL`
2506), `src/hunt.rs` (`find_opponent`, fight + journal `hunts.log`), `src/arena.rs` (`power`, `total`, simulated win chance,
`Command::Fight`), `src/fortress.rs` lines ~300–370 (`should_collect`, `collect`, `minutes_to_full`), `src/guild.rs`
(`battles`, `GuildJoinAttack/Defense`), `src/schedule.rs` (`schedule::next`), `docs/scrapbook.md`, `docs/guild.md`,
`docs/architecture.md` (pitfalls), `docs/controls.md` (session conflict note).
