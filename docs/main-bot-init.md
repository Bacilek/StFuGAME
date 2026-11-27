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
- NEVER spends gold, with exactly one exception class decided so far: it may SELL gems (income, not spending). Anything
  else that costs gold (e.g. a gem-mine search, 150 g) needs an explicit ❓ decision – see §6.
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
- Windows 11 desktop. Tray icon (`tray-icon`): **ON / OFF** (the main switch), "I'm playing (2 h)", Dry-run on/off, Open log,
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
Quiet window (config, default 00:00–02:30): the bot does not log in at all, even when ON, unless the user explicitly
overrides ("I'm done" button). The user's play time is "not fixed", so the window is only a default; the hard protections are below.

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
  refreshes planned battles. ❓ Battle times / how far ahead the leader schedules them → poll cadence (a poll every ~30 min
  while ON is cheap; one more right before the known battle time).
- **Once-a-day free battles (✅ docs/battles.md, user-approved there):** Demon Portal (`PlayerPortalBattle:`, level ≥ 99,
  does NOT use the Dungeons cooldown), Guild Portal (`GroupPortalBattle:`), Guild pet vs hydra (`GroupPetBattle:0`, NEVER
  `use_mushroom: true`; refused if the guild has no pet = expected). Retry rule: a kind counts as done only when the state no
  longer offers the fight; otherwise retry hourly, max 4/day.
- The bot never joins/leaves guilds or buys guild skills (user does).

### 6.4 Gem Mine + selling gems (P1/P2) ✅ (`src/gems.rs`, docs/fortress.md "Gem Mine")
- Cycle: gem search takes ~50 min; a finished search is collected with `FortressGemStoneSearchFinish { mushrooms: 0 }` (needs a
  free backpack slot, ✅ rule: collect when ≥ 2 slots are free, or 1 slot free and the gem can be socketed right away); the gem
  type is known before collecting from `gem_search.target`. Then socket or sell, then start the next search.
- **Selling gems is allowed** (user). **❓ Starting a search costs ~150 g** (a decision: allow it as the one gold exception
  with a cap, e.g. only while gold > X or max N searches/day? The user said "no gold spending", then also "start gem mining
  automatically" – these conflict, ask). StFuGAME starts a search only when gold stays ≥ 2× the shop reserve + next fortress
  build; the new project has no shop logic, so it needs its own reserve rule (config: `gold_keep`).
- ❓ **Socketing**: StFuGAME socketed the gem where `socket_gain` (Arena formula + main/CON balance, weapon gem ×2) is highest
  and above `MIN_SWAP_GAIN`; a replaced gem is lost. The user handles equipment by hand → default proposal: the bot only
  socket-swaps when the gain is clearly positive (main attribute/CON/black over a worse/empty socket), sells the rest, and
  alerts for anything it cannot place (rare tier). Keep ≤ 2 loose gems (`MAX_LOOSE`).
- Selling: command `SellShop { inventory/position }` (whitelisted in StFuGAME's `safe.rs`), accepted ONLY when the item at that
  position is a gem. Epic items etc. are never touched.
- The Gem Mine is limited to level 1 until character level 125 (a rule of StFuGAME's fortress logic; the user's main
  decides).

### 6.5 Underworld: collect gold and souls (P2) ⏳ NOT built in StFuGAME
No code or captures in StFuGAME (`docs/nakeds.md` only keeps a naked-player list for Underworld attacks). sf-api 0.4.4 knows the
Underworld (`gs.underworld`: buildings Gold Pit, Soul Extractor, … with production/limits like the Fortress; commands for
collecting, building, upgrading, attacking, `UnderworldCollect`-like ⏳ verify exact names in the crate source).
Do: model it exactly like Academy XP: store per resource `per_hour`/`limit`/last collectable; collect at ≥ 50 % of limit
or ≤ 45 min before full. Collecting is free. Never build/upgrade/lure/attack (user's decisions). Needs one capture of the
collect request from the user's browser (DevTools → Network, `cmd.php`, the request line + response) if sf-api lacks it.
Can some resource overflow-stop like the Academy? Assume yes, never let it.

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
- ❓ Does the user want the bot to use the hourly slot on Tower/Twister at all times, or prefer normal dungeons until the
  win estimate says yes? (default: estimate-gated.)
- **Loot problem:** every win drops items into the backpack and the bot is not allowed to sell non-gems → backpack fills →
  Dungeons stop ("not with a full inventory"). ❓ Decide: (a) the user empties the backpack in his daily session and the bot just
  alerts when ≤ 2 slots are free (default), (b) allow selling plain non-epic items (a gold GAIN) with strict rules.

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
- **Alerts** (`alerts.rs`: log line + Windows toast + a "needs you" list in the status file): backpack almost full, a gem the bot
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
1. Candidates sorted by `gain × P(win)` (expected new items), require `gain ≥ MIN_GAIN` (start 3) and `P(win) ≥ 0.85`
   (config; ❓ the user said lost HoF fights do not bother him but we should focus on WINNING the ones that bring items; so
   the threshold favours wins but may drop to ~0.7 for very high gain, e.g. gain ≥ 8).
2. Refresh the target (`ViewPlayer`), recompute gain + win chance; below threshold → next.
3. Win chance: start with StFuGAME's cheap power formula (`arena::power`: 100 % main attribute + 80 % CON + 27 % LCK + 2 %
   secondary; `SIDE_WEIGHT`) as a pre-filter, and the **real fight simulation** (sf-api `simulate`, used for the Arena in
   `src/arena.rs`) for the decision. Log predicted vs actual to calibrate.
4. `Fight { name, use_mushroom: false }` only when `cooldown_free`.
5. After: `ViewScrapbook` + `Update`; journal `vs <name> | class/level/honor | predicted gain, P(win) | win/loss | scrapbook A -> B`;
   "no candidate" lines carry the REASON counts (too strong / no missing item / cache empty / rejected by gain).
6. Daily cap (config) on hunts so nothing runs wild; stops when the scrapbook is complete.

### 7.4 Metrics
Scrapbook % per day, items per fight, share of hunts without a candidate, `ViewPlayer` per gained item, win rate vs predicted.
Target to beat: the old bot's 2.5 items/win and 1.3 % hit rate.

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

**Answered by the user:** scope widened as in §1; Academy ≥ 50 % fine; scrapbook: weight classes/armor types/weapons by what
is missing, search a wider spectrum without a fixed power/honor bound; sign up for attacks/defenses/raids (yes); plays in a
browser via a Steam-linked login, ~00:00–02:00 (not fixed); lost Hall of Fame fights are fine but focus on WINNING the
item-bringing ones; no Arena fights (unless the 10 daily XP wins are still open); manually switching the bot off/on once a
day is acceptable; no mushrooms, no gold spending, selling gems allowed.

**Open ❓ (ask first, record in precedents):**
1. Gem search start costs ~150 g: allow with a gold cap, or never? Socketing by the bot or sell/alert only?
2. Backpack policy for dungeon/Tower/fortress loot: alert only, or allow selling plain non-epic items?
3. Main character: class, level, rank, scrapbook %, Fortress/Gem Mine/Underworld/Arena Manager/Tower unlocked? Honor range?
4. "Věhlas" = Hall of Fame honor? Minimal win probability for a hunt (default 0.85) and minimum gain (default 3)?
5. "Verbování vyjáků": soldiers recruiting/training (assumed)? Allow soldier level upgrades? Collect wood/stone too?
6. Quiet window default 00:00–02:30, auto-resume after 3 h? Real window title / does a tab keep an open connection?
7. Underworld: please capture (browser DevTools → Network) the "collect gold" and "collect souls" requests + responses.
8. Guild battle times and how far ahead the leader schedules them.
9. Twister/Tower: estimate-gated (default) or always?
10. Alerts: toast + log enough? Daily report wanted?
