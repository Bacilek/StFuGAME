# INIT: "Main Night-Shift Helper" – an S&F bot for ONE main character (the user's real, hand-played account)

> Handover document for a NEW project, written 2026-11-27 from the experience of the StFuGAME project (12 bot characters,
> ~7 weeks of live runs), revised the same day after the user's answers (v2). Move this file into the new repository
> (e.g. as `docs/init.md`) and condense §2 into its `CLAUDE.md`. Nothing here is implemented yet.
> ✅ = verified live in StFuGAME, ⏳ = unverified / a guess, ❓ = question for the user: ask, then record the answer in
> `docs/precedents.md` before building that part.
> The user does not know Rust (knows C#, comparisons welcome). Communicate with the user in Czech; code, docs, commit
> messages in English.

---------------------------------------------------------------------------------------------------------------------

## 1. Vision and scope (user, 2026-11-27)

**Ritual the user wants:** once a day (around the midnight reset, he plays roughly 00:00–02:00, not a fixed rule) he logs
in by hand and does the "thinking" parts: **expeditions, the shop, pet fights** (plus equipment, attribute buying, Fortress/
Underworld upgrades, hand-picked pet attacks). Then he switches the bot ON and does not have to look at the game for the rest of
the day. If it gets too complicated, "switching the bot off and on once a day" is fine – no need to over-engineer.

**The bot automates everything that would otherwise need checking several times a day**, with the hard limits:
- NEVER spends mushrooms.
- Gold: the bot spends NO gold except the Gem Mine search (~150 g each; user 2026-11-27: "technically yes, for the gems")
  and it may SELL gems (income). Anything else that costs gold needs an explicit decision. A search starts only while gold
  stays >= a configurable `gold_keep` (the user's main holds ~26 M gold, so practically unlimited).
- **Every mechanic is gated twice (user 2026-11-27):** (1) a mechanic runs ONLY when the character meets its unlock
  requirements (level, building built, feature present in the game state – see §6.0), so nothing is attempted before it exists;
  (2) every mechanic has its own on/off **toggle in the app** (persisted in `data/toggles.json`), changeable at any time,
  taking effect on the next pass (a running action finishes, nothing is interrupted halfway).
- Never touches what the user does by hand (list above) and never takes anything away from the user's daily routine
  (it must not use up things he wants to do himself, e.g. daily expedition Thirst for Adventure, shop passes).

**The jobs** (details §6–§9, the catalog is also where the bot's ideas for more minmax live):
1. Fortress Academy XP collection (≥ 50 % of capacity) – §6.1
2. Scrapbook hunting, much more effective than the old bot – §7 (the most important piece)
3. Guild fights sign-up (attack, defense, raid) + the free once-a-day guild battles – §6.3
4. Gem Mine: collect, socket/sell, (start a search only if the user allows the gold) – §6.4
5. Underworld: collect gold and souls – §6.5
6. Arena Manager (idle game): upgrades by the user's breakpoint list, prestige rule – §6.6
7. Dungeons / Twister / Tower / Portals: the hourly fight, never for mushrooms – §6.7
8. Fortress: soldier recruiting, attacks with 1 soldier, counter-attacks – §6.8
9. Small free dailies (calendar login bonus, free Wheel spin) and an "alerts" channel for things only the user can solve – §6.9
10. **Yield to the user the instant he logs in himself** (no kicking) – §5. Designed FIRST.

**NOT done** (user): Arena XP wins ("focus the scrapbook"; the one exception: if the day's 10 Arena XP wins are still
missing late in the evening, it may finish them – scrapbook-aware, §7.6), Tavern/expeditions, shopping, attribute/gold
spending, pets' fights, Underworld/Fortress building decisions, guild joining/leaving/skills.

---------------------------------------------------------------------------------------------------------------------

## 2. Hard rules (copy into the new CLAUDE.md)

- **NEVER spend mushrooms.** Everything goes through ONE chokepoint (`safe::send`, §10) with a command WHITELIST and a
  mushroom WATCHDOG (a decrease of the mushroom count → stop the app + dialog; allowance is 0 forever, no exceptions
  mechanism needed). Add a command to the whitelist only after verifying it costs no mushrooms. Never allow anything
  with `Mushroom` in its name, `BuyBeer`, `TimeSkip::Mushroom`, `GambleMushrooms`, `use_mushroom: true`, hourglass skips.
- **Gold watchdog (new, stricter than StFuGAME):** a drop of gold after a command is only allowed for commands explicitly
  marked "may cost gold" (initially none). Selling a gem raises gold; the sell command is accepted only if the item at
  that backpack position IS a gem (check the item type in the current state before sending). Never sell anything else.
- **Never read `.env`.** Credentials only from `.env` (`SF_USER`, `SF_PASS`, `SF_CHARACTER`, optional `SF_SERVER`), never
  logged, never committed; `.env` in `.gitignore` from the first commit.
- **Fight only OFF cooldown.** The server ignores `use_mushroom: false`: a fight on cooldown silently costs a mushroom (✅
  learned the hard way). After our own fight the next one only with a NEW cooldown time from the server later than our
  fight (`safe::cooldown_free` in StFuGAME; dungeon timer refreshes only with `UpdateDungeons`, not `Update`).
- **Human-like pacing**: random 2.5–7 s pause before every command, never spam. Hard 60 s timeout on every request (sf-api's
  client has none; a hung request froze a character for 30 min ✅).
- **Yield to the user** (§5) beats every other rule except the mushroom rule.
- Add each feature separately, the user tests it (second account / test character first). Dry-run mode (log what it WOULD do)
  for every new feature before it may send anything.
- After every change: commit (English) + push; keep docs current (`docs/status.md` handover, one doc per feature with a
  "Verification status" table). The user may `/clear` at any moment.
- Unsure about a decision → ask the user, write the answer to `docs/precedents.md`, follow it later.

---------------------------------------------------------------------------------------------------------------------

## 3. Technology (what worked)

- Rust, crate **`sf-api` (0.4.4 in StFuGAME; check crates.io for a newer one first)**, `tokio`, `dotenvy`, `serde_json`,
  `chrono`. Reference of API usage: github.com/tjira/rsfb (do not copy, only look).
- Windows 11 desktop. Tray icon (`tray-icon`): **ON / OFF** (the main switch), "I'm playing (2 h)", Dry-run on/off, one switch per mechanic (§6.0), Open log,
  Exit. A window is optional; the old project has a tao+wry window, for one character tray + log + a small status text file is
  enough (a status/"what did the bot do today" page can come later). Release build has no console
  (`#![windows_subsystem = "windows"]`), single-instance guard (named mutex).
- No `cargo run` while the tray build runs (single instance); a release build needs the app exited (locked exe). After work
  `cargo clean --profile dev`; never touch the `target/release` of a running app.
- State that must survive restarts → small JSON files in a local gitignored `data/`. Logs in `logs/` (a capped
  `progress.log` + uncapped journals per feature: `hunts.log`, `idle.log`, `gems.log`, `fortress.log`, `session.log`).
- Suggested layout:

| File | Role |
|---|---|
| `main.rs` | start, single instance, tokio runtime, tray, the scheduler loop |
| `safe.rs` | the ONLY path to the server: whitelist, cooldown guard, mushroom + gold watchdog, pacing, timeout |
| `session.rs` | copy of sf-api `SimpleSession` + `send_raw` (raw keys that sf-api ignores) + request timeout |
| `presence.rs` | "is the user playing?" detection, ejection backoff, quiet hours (§5) |
| `schedule.rs` | next-due-time logic over all jobs (StFuGAME has `schedule::next`) |
| `academy.rs` / `fortress.rs` | XP collection, soldiers, attacks, counter-attacks (§6.1, §6.8) |
| `guild_battles.rs` | sign-up + once-a-day guild battles (§6.3) |
| `gems.rs` | Gem Mine + selling (§6.4) |
| `underworld.rs` | collecting gold/souls (§6.5) |
| `idle.rs` | Arena Manager (§6.6) |
| `dungeons.rs` | hourly fight incl. Twister/Tower/Portals (§6.7) |
| `scrapbook.rs`, `crawler.rs`, `cache.rs`, `hunter.rs` | the scrapbook system (§7) |
| `alerts.rs` | things only the user can fix → log + toast (§6.9) |
| `report.rs` | `report!` macro = println + timestamped line in `logs/progress.log` (keep last ~100) + journals |

---------------------------------------------------------------------------------------------------------------------

## 4. Pitfalls of sf-api and the server (✅ from live runs)

- **Stale state:** sf-api updates parts of the state only when the server sends them → after a game command send `Update`
  and decide on the fresh state; the Dungeons timer is only refreshed by `UpdateDungeons`.
- **Login / session:** logging in via the S&F account (SSO), the user logs into the browser through his Steam account – the
  same S&F account/character (❓ verify it is the same account login path as the bot's; the bot needs an S&F account
  login+password, the Steam-linked account may need a password set). One character = one live session; the last login
  wins and the other gets `sessionid invalid`. In StFuGAME sessions died after ~7–10 min in the multi-character setup
  (⏳ unknown for one character – measure, §5.1).
- **A bot login kicks the user** if he is playing that character (docs/controls.md). See §5.
- Fights have no duration: the response carries the result (`gs.last_fight`). The only wait is our pacing.
- **Server values beat the FAQ.** Unknown/unmapped server data must never stop the bot: log and continue.
- Hall of Fame fights (`Command::Fight { name, use_mushroom: false }`) share the Arena cooldown (≈10 min) but do NOT count
  toward the 10 daily Arena XP wins ✅.
- `Command::HallOfFamePage { page }`: ~51 players per page (name, rank, level, honor, class, guild); `page = (rank - 26) / 51`;
  `gs.hall_of_fames.players_total` is the whole size (0 until a page was requested). Ordered by honor, NOT by power.
- `Command::ViewPlayer { ident: name }` → `gs.lookup.lookup_name(name)` = `OtherPlayer` (level, class, attributes, rank,
  honor, **`equipment`**). One request per player = the expensive call.
- `Command::ViewScrapbook` (read-only) → `gs.character.scrapbook` (`ScrapBook { items: HashSet<EquipmentIdent>, monster }`);
  `item.equipment_ident()` = `EquipmentIdent { class, typ, model_id, color }`.
- Free backpack slots matter: collecting a gem, dungeon/Tower loot, fortress loot all need a free slot; "not with a full
  inventory" is a rule for Dungeons (✅). The bot does NOT manage the user's inventory → §6.9 alerts.

---------------------------------------------------------------------------------------------------------------------

## 5. "Never kick the user" – design FIRST

### 5.1 Facts and unknowns
- ✅ Whoever logs in last wins. Bot → user: a bot login kicks the user out of the browser. User → bot: harmless, the bot
  just gets `sessionid invalid` (or a natural expiry looks identical).
- ⏳ No presence API on the server side.
- The user plays in a **browser** via a Steam-linked login (answer 2026-11-27), mostly ~00:00–02:00 (not fixed), and starts the
  ritual himself. Phone play unlikely (❓ confirm; it would be invisible to the PC).
- ⏳ **Phase-0 experiments** (log results in `docs/session.md`): (1) bot logged in, idle `Update` every 60 s: does the session
  die on its own and when? (2) user logs into the browser: bot gets `sessionid invalid`? does the browser stay logged in
  when the bot only reads afterwards? (3) bot logs in while the browser is open: how exactly is the browser kicked? (4) does a
  character-name login (not SSO) behave differently?

### 5.2 Primary mechanism: explicit state machine + safety net
The user's ritual makes this simple: **the bot is OFF by default after a start; the user switches it ON when his session
is done** (tray ON/OFF; a global hotkey is a nice-to-have).
States: `OFF` (never logs in) → `ON` (works) → `EJECTED` (got `sessionid invalid` that looks like a user login) → stays
off **until the user presses ON again, or** an auto-resume after a long timeout (default 3 h, only if presence checks are
clear).
Quiet window (config, default 00:00–02:30, confirmed by the user 2026-11-27): the bot does not log in at all, even when ON,
unless the user explicitly overrides ("I'm done" button). **The quiet window can be changed on the fly (user):** buttons
"+10 min", "+30 min" (extend from now, also outside the default window) and "Skip" (end the quiet period now), stored as
`quiet_until` in `data/state.json`. The user's play time is "not fixed", so the window is only a default; the hard protections are below.

Safety net layers (ANY "user may be here" blocks a login or aborts a visit):
1. **Network detection ⏳ (best idea for a browser player):** resolve the game server host(s); list the TCP connections of
   OTHER processes (`GetExtendedTcpTable` / `sysinfo` + netstat) to those IPs. Browser keep-alive connections to the server
   mean "a tab is open"; the bot's own connections (its PID) are ignored. Needs checking how long an idle tab keeps a
   connection – may show "tab open" not "playing". Treat "tab open and the user active (layer 2)" as present.
2. **Recent input (`GetLastInputInfo`)**: input in the last 5 min AND layer 1 or 3 true → present.
3. **Window titles (`EnumWindows` + `GetWindowTextW`)** containing "Shakes & Fidget"/"SFGame" (only the ACTIVE tab title is
   visible; ❓ find the real title with the user).
4. **Manual "I'm playing" (2 h, auto-expiring)** – also the only cover against forgotten cases.
5. **Mid-session ejection heuristic:** `sessionid invalid` during work is ambiguous (natural expiry vs user). Wait ~2 min, check
   layers 1–3, relogin ONCE; if the new session dies again within 5 min → it is the user → `EJECTED`, no further attempts.
   (StFuGAME: max 3 losses in a row; a session lasting 5 min resets the counter.)
6. **Backoff** after any ejection: auto-resume only after 3 h (config), never repeating more than N times a day.
7. **Dry-run mode** for the detection itself: for the first days log "would log in now / blocked because X" without ever
   logging in, so the user can judge false positives/negatives.

### 5.3 Session style
Because the bot now does many things (hourly Dungeons, 10-min hunts, Arena Manager every ~20 min, Fortress timers), a
permanent session while ON is the natural fit: one login, keep it alive with the real work (and a cheap `Update` every
few minutes when idle if the session needs it – see Phase-0 experiment 1). If experiments show that idle sessions die
quickly, switch to short visits scheduled by the next-due time (the scheduler in `schedule.rs` supports both).
Visits/relogins always pass the safety net first.

---------------------------------------------------------------------------------------------------------------------

## 6. Job catalog (what to automate, with the StFuGAME experience)

Priority legend: **P1** = wanted explicitly, **P2** = wanted explicitly, needs captures/research, **P3** = the helper's own
suggestions for the user to accept/reject.

### 6.1 Academy XP (P1) ✅ (`src/fortress.rs`)
`gs.fortress.resources[Resource::Experience]`, `.production`: `per_hour`, `limit`, `last_collectable` (+ update time).
Collectable now = `min(limit, last_collectable + per_hour * hours_since_update)`. Command `FortressGather { resource:
Experience }` (free). **Collect when ≥ 50 % of `limit`** (user: 50 % is fine) or when it fills within 45 min
(`minutes_to_full = (limit - collectable) * 60 / per_hour`). A FULL stock stops producing – never let it overflow. XP stock
is separate from wood/stone. Also collect wood/stone at ≥ 50 % (free, ✅ in StFuGAME) ❓ ask whether the user wants that
(he uses them for his own upgrades; loot from attacks can exceed the cap, so overflow of production is cosmetic).

### 6.2 Scrapbook – see §7 (P1).

### 6.3 Guild fights + free guild dailies (P1) ✅ (`src/guild.rs`, `src/battles.rs`, docs/guild.md, docs/battles.md)
- Sign-up: `gs.guild.attacking` / `defending` hold planned battles (attacks include raids); our member entry shows joined
  (`battles_joined`: sf-api reads value % 100, raw `010`/`100`/`000`, a raid sign-up may be invisible → remember our
  sign-ups on disk). Not joined + future battle → `GuildJoinAttack` / `GuildJoinDefense` (free). Once per battle (kind+time).
  `not 24 hours member` right after joining a guild → retry after 4 h. ⏳ unverified in StFuGAME: whether `Update`
  refreshes planned battles. Battle times are never known in advance (user): sign-up is possible for 12 h and the battle
  follows. So check at fixed times **06:00, 12:00, 18:00** (user's proposal; every gap <= 12 h, so no sign-up window is
  missed; plus once right after the bot is switched ON and once at midnight+quiet-window end), and sign up for everything found.
  Each check is one `Update` (⏳ verify it refreshes `gs.guild.attacking/defending`; if not, a guild view command is needed).
- **Once-a-day free battles (✅ docs/battles.md, user-approved there):** Demon Portal (`PlayerPortalBattle:`, level ≥ 99,
  does NOT use the Dungeons cooldown), Guild Portal (`GroupPortalBattle:`), Guild pet vs hydra (`GroupPetBattle:0`, NEVER
  `use_mushroom: true`; refused if the guild has no pet = expected). Retry rule: a kind counts as done only when the state no
  longer offers the fight; otherwise retry hourly, max 4/day.
- The bot never joins/leaves guilds or buys guild skills (user does).

### 6.4 Gem Mine + selling gems (P1/P2) ✅ (`src/gems.rs`, docs/fortress.md "Gem Mine")
- Cycle: gem search takes ~50 min; a finished search is collected with `FortressGemStoneSearchFinish { mushrooms: 0 }` (needs a
  free backpack slot, ✅ rule: collect when ≥ 2 slots are free, or 1 slot free and the gem can be socketed right away); the gem
  type is known before collecting from `gem_search.target`. Then socket or sell, then start the next search.
- **Selling gems is allowed** (user). **Starting a search (~150 g) is allowed** (user 2026-11-27: gold for gems is the one
  exception). Rule: start when the mine is idle and gold afterwards >= `gold_keep` (config). The gold watchdog allows a gold
  decrease only right after `FortressGemStoneSearch`, and only by about its price (refuse when the server price is far
  above ~150 g; the Gem Mine's price can grow with its level).
- **Socketing (user 2026-11-27):** when a gem raises the stats, socket it into the slot where the stats rise the MOST (StFuGAME:
  `socket_gain` = Arena formula + main/CON balance, weapon gem x2, `MIN_SWAP_GAIN`; a replaced gem is lost) – **but only
  when the backpack is full** (i.e. when the gem would otherwise block a slot/the mine). With free slots the gem simply stays in
  the backpack for the user's own decision. A gem with no stat gain is sold (gem selling is allowed); anything it cannot place
  and cannot sell raises an alert. Keep <= 2 loose gems (`MAX_LOOSE`).
- Selling: command `SellShop { inventory/position }` (whitelisted in StFuGAME's `safe.rs`), accepted ONLY when the item at that
  position is a gem. Epic items etc. are never touched.
- The Gem Mine is limited to level 1 until character level 125 (a rule of StFuGAME's fortress logic; the user's main
  decides).

### 6.0 Gating: unlock requirements + per-mechanic toggles (user 2026-11-27)
Each mechanic is a `Mechanic` entry `{ id, label, available(gs) -> Result<(), reason>, default_on }`; the scheduler runs it only
if `toggles[id] && available(gs).is_ok()`. The app shows one switch per mechanic (greyed out with the reason when
unavailable, e.g. "needs character level 105"). Availability is decided from the CURRENT game state, not from a hardcoded
level alone (a level is only the first check): the feature's data must exist in `gs`.
| id | Available when (⏳ verify each live; level numbers from StFuGAME docs) |
|---|---|
| `academy_xp` | `gs.fortress` is `Some`, Academy level >= 1 (the Academy needs Fortress 6 in StFuGAME's plan) |
| `fortress_military` | `gs.fortress` is `Some`, Barracks >= 1 (soldiers can be trained), a soldier ready/available |
| `gem_mine` | `gs.fortress` is `Some`, Gem Mine built (level >= 1; StFuGAME limited its own builds to char level 125) |
| `underworld` | `gs.underworld` is `Some` and the Gold Pit / Soul Extractor exist (production `limit > 0`) |
| `arena_manager` | character level >= 105 AND `gs.idle_game` is `Some` (the server may send it only after the unlock) |
| `dungeons` | level >= 10 style unlock: dungeon data present, a free backpack slot (alert otherwise) |
| `twister` | the Twister floor is offered in `gs.dungeons`; chain only after a >90 % HP win (docs/twister.md) |
| `tower` | character level >= 125, Light Dungeons 1-9 cleared, `gs.tower` present with 3 companions |
| `portals` | level >= 99 (Demon Portal, Guild Portal); guild pet battle: in a guild |
| `guild_battles` | in a guild (`gs.guild` is `Some`) and a planned battle exists |
| `scrapbook_hunt` | Hall of Fame data loadable, scrapbook not complete |
| `calendar_wheel` | always (daily bonus / free spin) |
A mechanic whose requirements are not met is skipped silently (one INFO log line per day with the reason), never an error.
A mechanic that becomes available later (level-up, building finished) starts by itself, if its toggle is on. Defaults:
every toggle ON except those flagged as ❓ decisions (`underworld_alu_collect` default OFF, soldier level upgrades OFF).
The toggle file is read on every scheduler pass (no restart). The tray menu mirrors the toggles; the "OFF" master switch of §5
overrides everything.

### 6.5 Underworld: collect gold and souls (P2) – capture received 2026-11-27 (user's main, server s31)
No Underworld code in StFuGAME. Captures from the user's browser (`GET cmd.php?req=UnderworldGather&params=<base64>&sid=...`):
| Request params | decoded | Collects | Evidence |
|---|---|---|---|
| `MQ==` | `1` | **gold** | `resources[2]` rose 2,665,602,925 -> 2,669,882,281 (+4,279,356 = 42,793 gold; = 1.5 x the 2,852,904 stock that became 0 in the save tail); the "gold collected" achievement counter rose by 42,793 |
| `Mg==` | `2` | **souls** | the user's label; this response still shows the 2,852,904 pair, so nothing gold-like changed |
- Mushrooms (`resources[1]` = 66) stayed 66 in both responses = free ✅. The response is the full state (`owntower.towerSave`, `resources`, `achievement`, ...).
- **sf-api 0.4.4 has `Command::UnderworldCollect { resource }` but it sends `UnderworldGather:{resource as usize + 1}` with
  `UnderworldResourceType { Souls = 0, Silver = 1, ThirstForAdventure = 2 }`, i.e. Souls -> 1, Silver -> 2: this contradicts the
  capture (1 = gold, 2 = souls).** Do NOT trust the enum mapping: send `Command::Custom` `UnderworldGather:1` (gold) and
  `UnderworldGather:2` (souls), whitelist exactly these strings, and verify with a before/after of the character's resources
  (gold must rise for `:1`, souls for `:2`). sf-api also has `ThirstForAdventure` (the "Adventuromatic", production per DAY),
  probably `UnderworldGather:3` ⏳ unverified; collecting it gives free Thirst for Adventure and competes with the user's
  hand-played expeditions → toggle `underworld_alu_collect`, default OFF, ask first.
- State: `gs.underworld.production[resource]` = `{ last_collectable, limit, per_hour }` plus `last_collectable_update` (the stored
  amount is out of date as in the Fortress: `collectable = min(limit, last + per_hour * hours_since_update)`),
  `souls_current` / `souls_limit` (collecting stops when the soul stock is full).
- Collect at >= 50 % of the limit or <= 45 min before full, like the Academy. Never build/upgrade/attack in the Underworld.
- Do not paste `sid=` values (a live session token) into files or chat.

### 6.6 Arena Manager (idle game) (P2) ✅ implemented + verified in StFuGAME (`src/idle.rs`, docs/idle.md)
Unlocked at character level 105. `gs.idle_game`, commands `IdleUpgrade { typ, amount }` (One/Ten/TwentyFive/Hundred, NEVER
`Max`), `IdleSacrifice` (= `IdlePrestige:0`). Currency "dollars" is not gold/mushrooms. Rules from the user:
- Every ~20 min a pass: buy toward the next **breakpoint** of the user's list (levels 25/50/100/250/500/1000/2500 double a
  building) – buy EXACTLY up to the target (no overshooting batches), buy as much of the next unreached step as affordable and
  invest nowhere else while saving for it. The full 70-step order (10 buildings × 7 breakpoints) is in docs/idle.md
  ("Full list"); port `idle::STEPS`. Past the end: cheapest next level.
- **Prestige rule:** sacrifice when the runes it would give (`sacrifice_runes`) ≥ the runes already owned (`current_runes`),
  the first one at 20 (20 → 40 → 80 …); runes are never spent; the +5 %/rune bonus survives. ✅ verified live 2026-11-07.
- The merchant (sells everything for mushrooms) is NEVER used.
- Journal `idle.log` with a state line per pass (runes, gain, resets, money).
- ❓ Confirm the user has the Arena Manager unlocked and wants the same list.

### 6.7 Dungeons / Twister / Tower / Portals (P1) ✅ (`src/dungeons.rs`, docs/dungeons.md, docs/twister.md, docs/tower.md)
- One fight whenever the hourly cooldown is over, NEVER for mushrooms; choice: lowest enemy level, at a similar level weaker
  stats (`Dungeons::current_enemy`). Not with a full inventory. Guarded by `cooldown_free` + `UpdateDungeons` for fresh timers.
  Dungeon wins also fill the scrapbook's MONSTER part (bestiary) – good for the % bonus.
- **Twister:** a win with > 90 % HP left leaves the dungeon timer in the past → the next floor is free (chain), command
  `PlayerDungeonBattle:15/0` (✅ capture + implemented, see docs/twister.md; `safe::forget_dungeon_fight`).
- **Tower** (level 125+, 4 vs 1 with the 3 companions, `PlayerTowerBattle:<level>/0`, shares the hourly cooldown): a lost fight
  burns the slot → only fight when a win estimate (sf-api `simulate` supports companions) says it is likely; the bot cannot
  gear the companions (the user does by hand; StFuGAME's companion/wash logic is NOT part of this project). Win reward:
  +1 % City Guard reward and an epic (needs a free slot).
- Portals as in §6.3.
- **Opponent choice and the failure ledger (user 2026-11-27):** for every fight kind (each dungeon, Twister, Tower, ...)
  choose the target by the fight simulator (sf-api `simulate`), or by enemy level when the simulator cannot judge; **when a fight
  is lost, write it down and switch target.** `data/fights.json` keeps one row per fight kind/dungeon: `{ current_enemy,
  losses, last_loss_our_level, last_loss_at, enemy_hp_left_pct }`. **Ranking rule (user 2026-11-27, replaces level/day
  thresholds): ignore our level and calendar days; what matters is how much HP the enemy had LEFT after our last fight against
  him (`enemy_hp_left_pct`, from the fight result / `gs.last_fight`).** The next free slot goes to the row whose enemy
  was closest to death (lowest remaining HP %); never-tried rows are ranked by the simulator's predicted remaining HP % /
  win chance (or enemy level when the simulator cannot judge). A win simply makes that row top again. Store the percentage after
  EVERY fight, wins included (a win = 0 %). A lost fight burns the hourly slot, so after a loss the next slot goes to the
  now-best row. A small table in the app shows the ledger (kind | enemy | fights | losses | enemy HP left at last fight | rank).
- **Loot problem (user 2026-11-27, replaces the earlier draft):** wins drop items, the bot never sells non-gems → the backpack
  fills. The user empties it in his daily session. The bot must NOT stop wholesale. Cleanest solution: a transient,
  per-mechanic **BLOCKED state** (separate from the user's toggle; the toggle is never flipped by the bot): each mechanic
  declares `needs_free_slots: n`; when fewer slots are free, the scheduler marks exactly those mechanics `Blocked(reason: backpack
  full)` – dungeons, Twister, Tower, gem collect/search – while all others (Academy XP, Underworld, guild sign-up, scrapbook hunts,
  Arena Manager, soldiers, ...) keep running. The app shows them as "waiting: backpack full" (not as OFF) and they resume
  by themselves the moment slots free up. One taskbar-flash alert per block episode, cleared automatically when it ends (§6.9).
  The user's own switches stay exactly as he set them. The gem socketing rule above is the only way the bot frees a slot itself.

### 6.8 Fortress soldiers, attacks, counter-attacks (P2) ✅ (docs/fortress.md "Soldiers and attacks", `fortress::military`)
User asked for attacks "and mainly counter-attacks" and soldier recruiting ("verbování" – read as recruiting/training soldiers;
❓ confirm he does not mean something else):
- Train melee soldiers automatically up to the maximum (a soldier costs ~15 wood + 5 stone, ~10 min; cheap). Wood/stone
  are needed, not gold; the Barracks level limits the count (user builds it).
- Attack with ONE soldier at a time (`FortressAttack { soldiers: 1 }`), preferring the opponent the fortress offers; an attack always uses
  up the soldier, so it must be worth more than one soldier (loot vs cost rule; a won attack gave ~632 wood + 196 stone +
  honor ✅). **Counter-attacks** via `FortressSetCAEnemy` (✅ whitelisted, the main source of resources per the user's old
  notes). Free change of the opponent: only when the server offers it free; `FortressNewEnemy` with gold/mushrooms is never used.
- The user's rule: NEVER upgrade the Wall; never speed up builds (not in scope anyway).
- sf-api commands: `FortressBuildUnit { unit: Soldier, count }`, `FortressAttack`, `FortressSetCAEnemy`, `FortressUpgradeUnit`
  (soldier level upgrade costs resources, ❓ allow? default: no, it is a build decision).
- Loot may exceed the storage cap ✅ (only build time is a bottleneck for the user).

### 6.9 Small dailies and alerts (P3, helper's suggestions – ask the user)
- ✅ Daily login bonus (`CollectCalendar`) and the one free Wheel of Fortune spin a day (`daily.rs`, never for mushrooms or lucky coins).
- ✅ Free beer (first beer of the day is free with the "Thirsty Wanderer" Belt enchant 71): it is Tavern territory → leave to the
  user unless he wants it (❓).
- **Alert channel (user 2026-11-27): the app must flash/glow orange in the Windows taskbar** like other apps asking for
  attention. Implementation: a small always-present (minimizable, never hidden) status window so the app owns a taskbar button;
  `FlashWindowEx` with `FLASHW_TRAY | FLASHW_TIMERNOFG` (flashes until the user brings the window to the front), optionally a
  taskbar overlay badge (`ITaskbarList3::SetOverlayIcon`) with the number of open alerts, plus a line in the window's alert list. The
  window lists each alert with a "dismiss" button; the same alert is not re-raised until it clears and returns. Fallback: a
  toast. This replaces "tray-only" in §3: tray icon AND a taskbar window.
- **Alerts** (`alerts.rs`: log line + the flash above + a "needs you" list in the status file): backpack almost full, a gem the bot
  could not place, Academy/Underworld stocks overflowing because the bot was OFF, guild battle sign-up refused,
  session ejection, the event calendar (weekly events start Friday 00:01 – Sunday 23:59; see docs/events.md), Tower win estimate
  suddenly positive, scrapbook hunt found a legendary-wearing target. ✅ StFuGAME has `docs/alerts.md` (a bell with the user's answers).
- A tiny daily "what the bot did" report (XP collected, fights, scrapbook % before/after, gems sold, runes) – 20 lines in
  `logs/daily.md`; the user can glance at it after his midnight session.
- Possible later ideas (NOT suggested for now): Witch/toilet/blacksmith/weapon shop/potion management and the Tavern are
  hand territory; don't automate.

### 6.10 Cooldown budget (so the jobs do not fight each other)
| Resource | Used by |
|---|---|
| Arena/HoF fight cooldown (~10 min, shared) | scrapbook hunts (§7), the optional leftover Arena XP wins |
| Dungeons hourly slot (shared with Twister + Tower) | §6.7 |
| Demon Portal / Guild Portal / Guild pet: once a day each | §6.3 |
| Fortress soldier training/attack | §6.8 |
| Unlimited free calls | `Update`, `ViewPlayer`, `ViewScrapbook`, `HallOfFamePage`, collecting, Arena Manager upgrades |

---------------------------------------------------------------------------------------------------------------------

## 7. Scrapbook – the big one

### 7.1 Data model ✅ (port `src/scrapbook.rs` from StFuGAME)
- `ViewScrapbook` → bitmask (URL-safe base64): bits 1..=800 = monsters (bestiary: dungeon/Tower fights), bits 801..4224 =
  items. sf-api's table maps 36 positions onto already-existing idents → **3358 distinct item idents** (539 accessories, 749
  weapons/shields, the rest armor).
- **The game's percentage = (owned items + seen monsters) / 2506** ✅ (fitted: four 2-decimal profile values; the user's main
  showed 27.37 % = 686/2506). The per-category profile percentages do not reproduce; show only the total.
- Items enter the scrapbook by owning one once, or **by beating a player who wears it** ✅ (a win vs a player with ~10 items:
  +5, only the missing ones).
- `missing_on(equipment, scrapbook)` counts an opponent's worn idents we lack. Other classes' items count, they are exactly
  what we can never find ourselves.

### 7.2 What went wrong in StFuGAME (don't repeat)
`hunts.log`, 12 characters, 2026-10-14..27: 2431 scrapbook hunts, **2399 (98.7 %) found nobody**, 52 fights (all won, +129
items, 2.5 per win, best +12). Causes: (1) search from the BOTTOM of the Hall of Fame, weakest by honor = level-1 players in
starter gear; (2) a tiny "clearly weaker" pool (power ≤ 0.6 → 0.8 × ours, level cap); (3) 6 players/page inspected, ≤ 20
pages, one search per 30 min, result thrown away; (4) hunts ran only in leftover time; (5) the human looks at WHAT a player
wears and attacks him, the bot picked by power/honor only. The user's hand-play beat the bot for exactly these reasons.

### 7.3 New design: crawl → cache → hunt (user answers 2026-11-27 included)
**Separate FINDING targets (many `ViewPlayer` calls spread over time, cached on disk) from FIGHTING (one fight per free
Arena cooldown on the best target).** No Arena XP fights; hunts are the Arena cooldown's main user.

**A. Where are we missing the most? (user: "check what class/armor types/weapons we lack and choose classes by it")**
From the bitmask compute the missing set per `(class, slot/typ)` and per `model_id` bracket. Items are class-specific: a
player's class tells which pool his gear comes from, and the Hall of Fame LIST already shows class and level without a
`ViewPlayer`. So the crawler:
- weights each class by its missing items (e.g. Warrior armor 120 missing, Mage 40 → sample Warriors three times as often);
- learns the level ↔ `model_id` relation from the cache (which level brackets wear which model ids) and favours levels
  whose brackets contain many missing ids – gear tiers depend on level, so a level-100 and a level-300 player offer different items;
- uses the weapon/shield/accessory slots too (accessories are class independent: amulets/rings/talismans).

**B. Crawl** (inside the ON session, throttled, interrupted by every presence check):
- Sample the WHOLE Hall of Fame range randomly (not only the bottom), pre-scored from the list: class weight, level
  weight, not harvested recently. `ViewPlayer` the best pre-scored players; budget ~600 `ViewPlayer`/h at the 2.5–7 s pacing,
  configurable per hour/day; ⏳ check whether the server rate-limits `ViewPlayer` (none seen).
- **Opponent pool without a fixed bound (user's idea: "if my renown is 2000 also look at people with 4000+; it is almost
  certain I'd kill them – but no fixed boundary, find a rule"):** do not filter by honor/rank/level at all in the
  crawl; strength is decided by the win estimate (7.4). Honor ≠ power; high-honor players wear more/better items we lack,
  and for a strong main many of them are still weak targets. (Interpretation: "věhlas" = Hall-of-Fame honor, ❓ confirm.)
  Learn the rule from data: log (opponent honor/rank/level/power, predicted win chance, outcome) and fit a threshold per
  stratum.
- **Cache** (`data/players.json`): per player `{name, class, level, rank, honor, equipment per slot, seen_at}`. **Gear changes
  daily** (a player may swap several items a day): the cache is ONLY a pre-score; before every fight the target is
  re-`ViewPlayer`ed and the gain recomputed from the CURRENT gear. TTL of an entry for pre-scoring ~3 days; a diff of
  slots flags "recently changed" players (changers are likely to wear new things → rescan).
- Skip players who were harvested with unchanged gear (store a per-player gear hash at harvest time).

**C. Hunt (one fight per free cooldown, presence OK)**
1. **No minimum gain (user 2026-11-27):** later in the game nobody with 3 new items will exist; fight the target with the
   MOST new items found so far, as long as gain >= 1. Sort by expected new items `gain × P(win)`; the only fixed floor is a
   win-probability floor `P(win) >= 0.7` (config) because a lost fight yields nothing (lost HoF fights are fine for the user, but
   we focus on winning the item-bringing ones). Prefer a slightly lower gain with a safe win over a high gain with a coin flip.
2. Refresh the target (`ViewPlayer`), recompute gain + win chance; below threshold → next.
3. Win chance: start with StFuGAME's cheap power formula (`arena::power`: 100 % main attribute + 80 % CON + 27 % LCK + 2 %
   secondary; `SIDE_WEIGHT`) as a pre-filter, and the **real fight simulation** (sf-api `simulate`, used for the Arena in
   `src/arena.rs`) for the decision. Log predicted vs actual to calibrate.
4. `Fight { name, use_mushroom: false }` only when `cooldown_free`.
5. After: `ViewScrapbook` + `Update`; journal `vs <name> | class/level/honor | predicted gain, P(win) | win/loss | scrapbook A -> B`;
   "no candidate" lines carry the REASON counts (too strong / no missing item / cache empty / rejected by gain).
6. Daily cap (config) on hunts so nothing runs wild; stops when the scrapbook is complete.

### 7.4 Metrics
Target to beat: the old bot's 2.5 items/win and 1.3 % hit rate. Also log win rate vs predicted and `ViewPlayer` per gained item.
**The statistic the user wants (one chart in the app, NOT the StFuGAME "scrapbook % over time" line, which hides that finding
new items keeps getting harder – a few days ago +8 items per attack was easy, now +3):** show the *difficulty of finding*
against how full the scrapbook is. Recommended single chart: X = scrapbook fill % (or days), Y = items gained per won hunt,
as a dot per fight (colour: win/loss) with a rolling median line and the "best candidate gain seen that day" line; optionally
a second small panel: candidates inspected (`ViewPlayer` count) per gained item and the share of crawls whose best gain was 1.
Also store per day: best candidate gain, median gain, number of candidates scanned, pool size not yet harvested. Source:
`hunts.log` (one machine-readable JSONL row per fight and per crawl).

### 7.5 Ideas worth a try (⏳ unproven)
- Players near our own rank ± a few pages wear similar tier gear in other classes; guild members of well-geared guilds via
  `ViewGuild` (cheaper way to find several well-geared players); friends.
- Items already owned by us on OTHER classes: nothing; only the ident matters.

### 7.6 The one Arena exception
If the day's 10 Arena XP wins are not done by ~21:00 (state: `arena.fights_for_xp < 10`), the bot may finish them before
midnight (user: only if still unwon). Among the 3 offered opponents pick the weak enough one wearing the most missing
items (a free scrapbook bonus), fight off cooldown only. Never otherwise.

---------------------------------------------------------------------------------------------------------------------

## 8. Where the old code lives (StFuGAME repo, read it, don't copy blindly)

`src/safe.rs` (chokepoint, whitelist, watchdogs, tests), `src/session.rs`, `src/scrapbook.rs`, `src/hunt.rs`
(`find_opponent`, fight + `hunts.log`), `src/arena.rs` (`power`, `total`, simulation, `Fight`), `src/fortress.rs`
(`should_collect`, `collect`, `minutes_to_full`, `military`), `src/gems.rs`, `src/idle.rs` (`STEPS`, `rune_rule`),
`src/battles.rs`, `src/guild.rs` (`battles` only), `src/dungeons.rs` (+ `twister_chain`), `src/schedule.rs`, `src/daily.rs`,
`docs/{scrapbook,guild,battles,idle,fortress,tower,twister,dungeons,alerts,architecture,controls}.md`.

---------------------------------------------------------------------------------------------------------------------

## 9. Safety chokepoint (`safe.rs`) – what to copy

- `send(session, cmd)`: refuse unknown commands; cooldown guards (`Fight`, `FightDungeon`, `FightTower`, twister chain);
  random 2.5–7 s pause; 60 s timeout; after the response compare **mushrooms (any decrease → `exit(2)` + dialog)** and
  **gold (a decrease not explicitly allowed → stop the job and alert)**.
- Initial whitelist: `Update`, `UpdateDungeons`, `ViewPlayer`, `ViewScrapbook`, `HallOfFamePage`, `FortressGather`,
  `FortressBuildUnit{Soldier}`, `FortressAttack{1}`, `FortressSetCAEnemy`, `FortressGemStoneSearchFinish{mushrooms:0}`
  (and `FortressGemStoneSearch` only if the gold exception is granted), `SellShop` (gems only, checked against the state),
  gem socketing (the exact command used by StFuGAME's `gems.rs`), `Fight{use_mushroom:false}`,
  `FightDungeon{use_mushroom:false}`, `FightTower{use_mush:0}`, `FightPortal`, `GuildPortalBattle`,
  `GuildPetBattle{use_mushroom:false}`, `GuildJoinAttack`, `GuildJoinDefense`, `IdleUpgrade{One..Hundred}` (affordable,
  never `Max`), `IdleSacrifice` (only when due), `CollectCalendar`, Underworld collect (after capture). Anything else
  refused. A unit test per forbidden family (mushroom variants pinned as forbidden).
- `send_raw` for keys sf-api ignores.

---------------------------------------------------------------------------------------------------------------------

## 10. Build plan (each step separately, user-tested on a test account first, dry-run before live)

0. Experiments (§5.1) + the ❓ answers → `docs/session.md`, `docs/precedents.md`.
1. Skeleton: `.env` (never printed), single instance, tray ON/OFF/I'm playing, logging, `session.rs` with timeout, `safe.rs`
   with whitelist + both watchdogs + tests. Login → `Update` → log the state.
2. `presence.rs` + state machine in dry-run (days of "would log in / blocked because X" lines, never logging in).
3. Academy XP (smallest feature; validates the loop) + Underworld collection once captured.
4. Guild sign-up + daily battles (portals, hydra).
5. Arena Manager (port; strongest tested logic).
6. Dungeons + Twister (+ Tower once the estimate exists).
7. Gem Mine collect/sell; search start only after the gold decision.
8. Fortress soldiers/attacks/counter-attacks.
9. Scrapbook: port `scrapbook.rs`, crawler + cache in dry-run (log the "top 20 targets by gain × P(win)"), then fights with a low
   daily cap; tune thresholds from `hunts.log`.
10. Alerts + daily report. Update docs after every step.

---------------------------------------------------------------------------------------------------------------------

## 11. Answers so far (2026-11-27) and OPEN questions

**Answered by the user:** scope widened as in §1; Academy >= 50 % fine; scrapbook: weight classes/armor types/weapons by what
is missing, search a wider spectrum without a fixed power/honor bound; sign up for attacks/defenses/raids (yes); plays in a
browser via a Steam-linked login, ~00:00–02:00 (not fixed); lost Hall of Fame fights are fine but focus on WINNING the
item-bringing ones; no Arena fights (unless the 10 daily XP wins are still open); manually switching the bot off/on once a
day is acceptable; no mushrooms; gold only for gem searches; selling gems allowed; **"věhlas" = Hall of Fame honor**;
**"verbování" = recruiting/training soldiers in the Fortress**; backpack full = alert only (orange taskbar flash), the user
empties it; Underworld collect captured (§6.5); every mechanic gated by unlock requirements AND a per-mechanic toggle in the
app (§6.0); the bot will be a completely SEPARATE new app/repo in a separate Claude session (no shared code except by copying).

**Answered 2026-11-27 (second round):** gems are socketed where stats rise most, only when the backpack is full; a full backpack
blocks only the mechanics that need a slot (transient BLOCKED state, never touching the user's toggles); the hunt has no minimum
gain (best available target, win-probability floor only) plus a "difficulty of finding" chart; wood/stone collection ON (he usually
sits above the cap thanks to attacks), soldier level upgrades he does himself (OFF); quiet window OK and adjustable with
+10 min / +30 min / Skip; guild checks at 06:00, 12:00, 18:00 (battles are never announced ahead: 12 h sign-up, then the battle);
Dungeons/Twister/Tower picked by simulator or enemy level with a per-fight-kind loss ledger and temporary skipping.

**Answered 2026-11-27 (third round):**
- **The character:** a **Blood Weaver (new class)**, level 61, rank 2537, scrapbook 38.59 %, Fortress and Gem Mine level 2 unlocked
  (Gem Mine level 2 by an early accidental upgrade). At level 61 several mechanics are NOT available yet (portals >= 99, Arena Manager
  >= 105, Tower >= 125) – the §6.0 gating handles it. **The app runs on the new main "Elowen" on server s32** (`SF_SERVER=s32`,
  `SF_CHARACTER=Elowen`); the Underworld capture (§6.5) is from the user's PREVIOUS main Bacilek31 on s31 (level ~200 with Tower
  companions), so the request format is proven, but the server host in the URL differs (s32.sfgame.eu) and Elowen (level 61) may not
  have the Underworld unlocked yet – the §6.0 gating (`gs.underworld` present, production limit > 0) decides, nothing is hardcoded.
  Bacilek31 was also the character of StFuGAME's "attack-me" mode and the Fortress attack captures (old docs mention him).
  **Blood Weaver caveats ⏳:** check that the chosen sf-api version knows this class (class enum, `EquipmentIdent.class`, scrapbook
  bitmask positions, attribute formula for the win estimate, the fight simulator); `arena::power` weights in StFuGAME exist only for
  the old classes – without a simulator for the class, the win estimate must fall back to power ratios. First task in the new
  project: a read-only probe that logs the character, class, equipment idents and scrapbook decoding.
  At level 61 and rank 2537 the Hall of Fame is far smaller in the "much weaker" direction than for a level-200 main: with
  a fixed rule the pool of surely-beatable players is small; so rely on the simulator, not on honor/level bounds (already the design).
- **Adventuromatic (Underworld, free Thirst for Adventure):** NOT collected by default; but a toggle `underworld_alu_collect`
  that collects it **only while an XP event (Exceptional XP) is active** (user: "option to toggle collect during an XP event").
  Weekly events run Friday 00:01 – Sunday 23:59 (docs/events.md in StFuGAME; detect the event from the game state/calendar, ⏳ find
  the field – StFuGAME read it in `src/events.rs`). Toggle states: Off / Only during XP event / Always. Needs the unverified
  `UnderworldGather:3` (sf-api: resource index 2) – verify before relying on it.
- **Daily report:** yes (`logs/daily.md`).
- **Session / presence (explained to the user):** not a decision, an experiment for the first days of the new project (§5.1).

**Elowen has NO Underworld yet (user 2026-11-27)**, so `underworld` is unavailable until it unlocks (§6.0 gating handles it: the
toggle is greyed out with the reason, and the mechanic starts by itself once `gs.underworld` appears with a production limit > 0).
Build order consequence: do the Underworld module LAST and only against the capture in §6.5 (it cannot be tested live on Elowen
until the unlock; test on Bacilek31/s31 or another character that has it, in dry-run first).

**Still open ❓:** only the Phase-0 experiments (§5.1).
