# Project status (handover document)

- 2026-11-29: final report for the friends built (local only): `roster/final/report.html` (animated race + line chart + jump reasons from daily snapshots + awards + bug hall of fame), data in `roster/final/data.json`. Generator scripts were throwaway (not in the repo).
- **2026-11-29 (user): the friends' character experiment has ENDED.** No further development is planned; nothing is pending verification that the user still cares about. Everything below is history. `docs/main-bot-init.md` was deleted from the working tree (the main-bot project lives elsewhere now).

- 2026-11-27: wrote `docs/main-bot-init.md` (v2, user answers included): handover for a NEW project automating the user's main (Academy XP, scrapbook crawl/cache/hunt, guild fights, gems, Underworld, Arena Manager, dungeons/Tower, fortress attacks, yielding when the user logs in). Nothing implemented; no change to this bot.

- 2026-11-14: Twister capture from the user analysed (`docs/twister.md`): a win with > 90 % HP left (91.4 % in the sample) leaves `characterstatus[21]` (dungeon timer) in the past, so the next floor is free; command `PlayerDungeonBattle:15/0`. User confirmed (shares the hourly cooldown, visit now and then, free chain) -> IMPLEMENTED the same day (`dungeons::twister_chain`, `safe::forget_dungeon_fight`), not in a release, unverified live; see `docs/twister.md` "Implementation". Verify the `[dungeons] Twister ...` log lines and that no mushroom is spent.

- 2026-11-10: blacksmith upgrades no longer count in item comparison (`inventory::at_target_upgrade`, `docs/inventory.md`): worn and new items are both rescaled to upgrade level 2 (/1.04 per upgrade, *1.04^2) before `compare`. Not in a release yet; unverified: that weapon damage also grows ~4 % per upgrade, and the exact factor (sf-api uses 1.04, rounding per step).

- 2026-11-10: naked-player scan (`src/nakeds.rs`, `docs/nakeds.md`): TestChar1 keeps the weakest naked player per level 5,10..200 in `roster/nakeds.json/.md` (bisection over the Hall of Fame, daily re-check). Not in a release yet, untested live; verify `[nakeds]` lines and the table after the first run (is `equipment` really empty for naked players, how long does the first scan take).

- 2026-11-09: gems the main character barely uses (< 5 %) go into an EMPTY companion socket of the class main attribute (`companions::gem_target`, capture in `docs/tower.md`); Tower floor 2 win captured. Not in a release yet.

- Release built 2026-11-08 18:23 (toilet tight-day rule, Epic Good Luck dice, level 2 upgrade of worn gear, portal retries, soldier training refresh, Twister out of dungeon counts). Verify: `[smith] Upgrading`, `[battles] ... try`, `[fortress] Training`, `[toilet] Threw`.

- 2026-11-08: guild/Demon Portal and pet battles are retried hourly (max 4) until the game state shows them done; soldier training refreshes the state after raids; Twister excluded from dungeon counts. Not in a release yet.

- 2026-11-08: worn gear gets a blacksmith upgrade to level 2 right after it is put on (`src/upgrade.rs`, `docs/blacksmith.md`); not yet in a release, verify the `[smith] Upgrading` lines.

- 2026-11-13: toilet - the thrown epic is the one with the fewest splinters; an epic is thrown only during Tidy Toilet Time, when the Tavern needs room, or with MORE than 6 epics in the backpack (replaces the full-backpack and 2026-11-08 tight-day rules; `docs/toilet.md`). Not yet in a release; verify `[toilet] Threw a epic` on a character with 7+ epics.

**2026-11-13 (Smithy first, release built 17:45 2026-11-13, tests green):** user wanted Smithy ASAP after char level 100; `pick_generic` now does Barracks 5 + smithy chain before LQ/Academy. Running Academy 11 (8 chars, ~3.6 days) is not cancelled, so those chars get the chain after it; Filminy/Květoš/Mimimimi11/Mrožik get it right after the current LQ 11. Release built, the user starts the bot.
**2026-11-08 (dice, NOT in a release yet):** Epic Good Luck: keep only the epic dice (`dice::choose_hold`, `docs/dice.md`). Tower floors have a normal cooldown (user).


**Release built 01:14 2026-11-08 (companion gear, faction title mail claim, Wash probe with position; the user starts the bot).** Check `[rewards] Claimed the faction title reward`, `[wash-probe]` on TestChar1. Open captures: `docs/todo.md` "Od uživatele potřebuji". Dice still plays on locked characters (cannot roll yet) - fix pending.


**2026-11-08 (user):** no companion enchants; gems for companions only if the main character would not use them (not implemented, needs a socket capture).


**2026-11-08 (companion gear, NOT in a release yet):** `src/companions.rs` step 1 of the Tower plan (`docs/tower.md`); Wash probe now sends `PlayerToilettWash:2/<pos>` and is re-armed on TestChar1. Next: Tower fight probe (step 2).


**2026-11-08 (faction title reward, NOT in a release yet):** one-off Mail claim `pending_faction_title` (2 legendary gems, 2 free slots) in `daily.rs`, whitelisted by mail name in `safe.rs`; verify `[rewards] Claimed the faction title reward` after the next release. Pagan Smithy: not a bug, the Gem Mine rush (char level 120+, Fortress 10+) and LQ 11 / Barracks 5 come first, the Smithy chain follows.

**2026-11-08 (checks, user asked):** pet feeding works (characters log `Not feeding ... refused today: true` 00:11-00:20 = the daily fruit limit was used right after midnight; `pets_feed_idx.txt` learned). Wash probe: marker `roster/TestChar1/wash_probe.todo` is gone but NO `[wash-probe]` line is in any log (progress.log keeps ~100 lines): result unknown, re-arm and read it right after the run. Game of Dice: nobody has it, every character logs `cannot roll yet` from 23:00 (the hourglass skip fires on locked characters; `dice::unlocked` trusts the `dice` key) - fix pending. Tower/Twister/Shadow implementation requested by the user; blocked on captures (`docs/tower.md` "Capture 2026-11-08": request line of the unequip missing).

**Release built 2026-11-07 17:26 (Twister + Shadow World excluded from the dungeon choice, re-arming Wash probe; the user starts the bot).** The probe runs again after midnight on TestChar1 (marker re-created); read `[wash-probe]`. User confirmed the client sends nothing but Poll + bare `PlayerToilettWash:` (many tries).

**2026-11-07 (Twister and all Shadow World dungeons excluded from the dungeon choice, docs/twister.md, docs/shadow-world.md; not in a release).**

**Release built 2026-11-07 (with the Wash probe; the user starts the bot).** Next:

**2026-11-07 (Tower companions, docs only + Wash probe code, NOT in a release):** design and captures in `docs/tower.md`; `src/wash_probe.rs` is a one-shot probe for TestChar1 (marker `roster/TestChar1/wash_probe.todo`), read `[wash-probe]` lines in its progress.log after the next release and write the result into `docs/tower.md`.

**Release built 16:03 2026-11-07** (Arena Manager full 70-step breakpoint list; the user starts the bot). Check `[idle]` lines follow the list (VIP/Snacks/Monster/Toilet appear once the earlier steps are done).

**2026-11-07 (Arena Manager full breakpoint list, NOT in a release yet):** all 70 steps are in `idle::STEPS` (docs/idle.md "Full list"); the bot needs a restart/release to pick it up.

**2026-11-07 15:50 (VERIFIED):** Arena Manager sacrifice works (six characters 27 -> 54 runes at 15:34-15:36) and the breakpoint list buys exactly to its targets (`docs/idle.md`). Open: the rest of the list from the user.

**Release built 13:59 2026-11-07** (Arena Manager breakpoint list up to DeadlyTrap 100, City Guard fresh Update before a shift; the user starts the bot). Check `[idle]` lines against `idle::STEPS`; the user still owes the rest of the list.

**2026-11-07 (Arena Manager breakpoint list, NOT in a release yet):** upgrades now follow the user's breakpoint order (`idle::STEPS`, exact targets, saving for the next step); the user still owes the rest of the list (after DeadlyTrap 100). `docs/idle.md`.

**2026-11-07 (City Guard stale state, NOT in a release yet):** a shift is only started after a fresh `Update` (Mimi lost the night: 10 h shift at 00:00:06 on the 23:57 state). `docs/city-guard.md`.

**Release built 13:34 2026-11-07** (idle.log; the user starts the bot). After the start read `roster/<character>/logs/idle.log`.

**2026-11-07 (idle.log, NOT in a release yet):** the Arena Manager writes a persistent `roster/<character>/logs/idle.log` (state per pass + sacrifices) to verify the prestige rule live; no sacrifice was seen in the logs so far (`docs/idle.md`).

**Release built 00:47 2026-11-07** (toilet fallback; the user starts the bot). Check `[idle] ... runes X, a sacrifice would give Y` at start (first live look at the Arena Manager prestige) and `[toilet] Threw a plain ...`.

**2026-11-07 (toilet fallback, in the 00:47 release):** a sacrifice goes in every day: epic -> loose gem (secondary/Luck gems are now held back from the gem sale while one is owed) -> from 20:00 the cheapest plain item (`docs/toilet.md`). Verify `[toilet] Threw a plain ...` after 20:00 on a day without epics/gems, and Pagan (1/2 on the TTT day, no epic left).

**Release built 00:48 2026-11-06 (Game of Dice; the user starts the bot).** Check `[dice] Rolled` lines.

**2026-11-06 (Game of Dice, in the 00:48 release):** `src/dice.rs` plays the hourly free game (roll, hold one type, one re-roll), hourglass skips from 23:00, `safe.rs` gates (never mushrooms, `Cooldown::Dice`). Never run on a real character yet; verify the ⏳ rows in `docs/dice.md` after the first release (re-roll payment guess 0, cooldown 3600 s, unknown epic face alert). Souls reward capture (+2970 from a 75-min expedition) in `docs/expeditions.md`.

**Release built 00:06 2026-11-06** (XP event beer cap 11, Lucky Coins/Souls in the expedition reward order; the user starts the bot). Check `beers n/11` in the log and the rewards picked on expeditions.

**2026-11-05 (Lucky Day, NOT in a release yet):** expedition rewards: reward order is now chain eggs > mushrooms > fruit > Lucky Coins (~50 a time) > other eggs > Arcane > Souls > gold > hourglasses (`tavern::choose_reward`, provisional, user tunes after seeing the volume; `docs/events.md`).

**2026-11-05 (XP event beer cap 11, NOT in a release yet):** user: tonight's Exceptional XP event = 1 free Belt beer + 10 paid = 11. `tasks::beer_cap` = server `beer_max` + 1 with the Thirsty Wanderer belt (`docs/events.md`). Open: Lucky Day event is unknown/unhandled (only in sf-api's enum); Forge Frenzy has no extra dismantles for task points. The release needs a rebuild + restart before midnight to pick this up.

**Release built 15:34 2026-11-05** (toilet unlock 3/1, Arena Manager prestige by the rune rule; the user starts the bot). Check `[toilet] Unlocking the toilet (pending unlock 3/1)` and `[idle] ... runes X, a sacrifice would give Y`.

**2026-11-05 (Arena Manager prestige, NOT in a release yet):** the user's rule (he had said it before, I had not recorded it): sacrifice when the runes it gives >= the runes owned, first at 20 (20 -> 40 -> 80 ...). `idle::sacrifice_due`, whitelisted only when due. Verify the first sacrifice live (`[idle] ... SACRIFICE`), see `docs/idle.md`.

**2026-11-05 (toilet unlock is 3/1, NOT in a release yet):** after the 15:00 start Mimimimi11, Mrožik, Wecros, Květoš, Sanek, Novotné, Pagan still saw the toilet locked (aura 0): the pending unlock that is left is `3/1` (6/1 was sent wrongly). `toilet::run` now sends 3/1 at level 100+ (and 32/1), then relogs. Arena Manager: working (`[idle]` buys, ~1M dollars each), NO prestige/runes (`IdleSacrifice` forbidden, timing undecided).

**Release built 15:00 2026-11-05** (power request against Modern Standby, retry after a minute without game state, 60 s request timeout; the user starts the bot). Check `[app] Power request ... set`.
**2026-11-05 (NOT in a release yet):** sf-api vendored + patched so a Stone wheel result cannot break the Update after the Underworld unlock (`docs/daily-rewards.md`).

**2026-11-05 (user):** Circus of Terror = dungeon 11 (index 10) opens without any unlock command (only on Bacilek so far). Waiting: Wheel of Fortune 2.0 unlock (~level 150, after an expedition; ident unknown, not whitelisted; `docs/daily-rewards.md`).

**2026-11-05 (NOT in a release yet):** Gem Mine upgrade no longer blocked by a stale collected search (`gems::search_active`, fortress probes `can_build` with finish cleared); log when a collect at mine 10+ brings no gem (Heart of Darkness = Underworld unlocked). Verify: a character that mined before upgrades the mine in the rush. Details `docs/fortress.md` "Gem Mine upgrade fix". 11th dungeon needs no unlock command (`docs/dungeons.md`).


**2026-11-05 (the PC slept 03:00-13:14, NOT in a release yet):** user: "TestChar1, Mimimimi11, Pagan stuck, still Thirst for Adventure at 2 pm". Real cause: Windows Modern Standby 03:00:06 -> 13:14:22 (System log, events 506/507; PC on AC, sleep timeout "never", lid action "do nothing"), every character frozen (City Guard shifts due 05:00-12:50 were collected 13:18-13:25), so ALU stood unused. `SetThreadExecutionState` (2026-10-21) does NOT stop it: `app::keep_awake` now also creates a power request (System + Execution required, log line `[app] Power request ... set`). Unverified; if it still sleeps: keep the screen on (DisplayRequired) or switch off Modern Standby/"sleep" in Windows (powercfg needs admin). Second finding: after one `Could not communicate` the character had no game state, so the main loop slept the 30 min maximum (`schedule::next` None); now 60 s + jitter. The 60 s request timeout in `session.rs` stays (sf-api has none) although the hang theory turned out wrong for these three. Check `Get-WinEvent -LogName System -Id 506,507` when characters idle again.

**Release built 22:04 2026-11-04** (relogin right after the toilet unlock, so `arcanetoilet` arrives; the user starts the bot). Check `[toilet] Threw a ...`.

**Release built 21:38 2026-11-04** (toilet unlock 6/1, fortress Gem Mine rush, Barracks 5, Smithy chain + soldier upgrades; everything marked "NOT in a release yet" from today is in; the user starts the bot). Check: `[toilet] Unlocking the toilet (pending unlock 6/1)`, `[fortress] Upgrading the soldiers`.

**2026-11-04 (fortress: Gem Mine rush + Barracks 5, NOT in a release yet, tests green):** user: from character level 120 with the Fortress at 10 the Gem Mine goes to level 10 before anything else (the Underworld needs level 125 + Gem Mine 10), gem searches pause meanwhile; characters around level 100 (from 95) get the Barracks to 5. Details `docs/fortress.md`. **Smithy chain + soldier upgrades done too (user answered the same day):** Wall, Archery Guild, Mages' Tower to level 1 first (never trained), then Smithy 5 from character level 95, soldiers upgraded right after the Smithy and whenever the material is there (`docs/fortress.md`). Soldier cap: soldier level < 5 x Smithy level (user). Unverified live: prices.

**2026-11-04 (toilet waiting as pending unlock 6/1, NOT in a release yet):** Mrožik, Chlamydie, Wecros, PajaRizz, Květoš (lvl 105-125) stood in the Tavern ("reward needs 2 free slots", 0 dismantles left, epics not sold) and logged `Looks locked` (aura 0, mana 0/0, pending unlocks `3/1, 6/1`). The toilet was NOT open: the user accepted the news popup by hand on PajaRizz and the response was `unlockfeature:6/1/` followed by `arcanetoilet:1/0/0/60` (his earlier capture 2026-11-01 was 32/1 with the same answer). The bot only unlocked ident 32. Fix: `toilet::run` also sends `UnlockFeature` 6/1 (whitelisted in `safe.rs`, this exact pair only); the 3/1 unlock stays untouched (unknown). The first probe-throw idea was dropped. Check after the next start: `[toilet] Unlocking the toilet (pending unlock 6/1)`, then `[toilet] After the unlock: aura 1, mana ...`. PajaRizz's alert was transient (1 free slot, a quest item sold right after; user: no panic). The 2-slot reward rule (user 2026-10-28) is unchanged.


**2026-11-01 (Smietanka button removed, release built 2026-11-01 22:08):** the "Smietanka slot free" button, its `guild_slot` command and `control::pin_lowest_level` are gone (Sanek/Wecros pins never landed: "not in the quick-join list"; their pin files deleted). `guild::join_pinned` stays for manual `guild_pin.txt`. Restart the bot to load it.
**Release built 2026-11-02 21:54 (Tavern last-resort epic honours slots needed, toilet epic for room, forced relogin of a locked 100+ toilet, toilet alert; the user starts the bot).** **2026-11-02 night 2 (toilet, NOT in a release yet):** user: there is NO Toilet Key, the toilet opens by itself at level 100; Pjotr's has aura and mana in the game but the bot sees it locked (server sends `arcanetoilet` only at login / after the unlock, sf-api parsing is fine). `toilet::run`: a level 100+ toilet that looks locked (no pending 32/x) starts a clock on the first sighting and after 2 h forces a fresh login (`Outcome::SessionLost`, `RELOGIN_EVERY`), repeated every 2 h while locked; log `[toilet] Looks locked at level 100+, asking for a fresh login`. A restart of the bot also fixes it. Verify that SessionLost really re-logs in and that the toilet then flushes.
**2026-11-02 night (toilet not used by Pjotr, NOT in a release yet):** user: the toilet is unlocked in the game and unused, the bot never threw. The bot treats it as open only with `arcanetoilet` `mana_total > 0`. `toilet::run` now raises a bell alert `toilet-locked` (level, toilet state, pending unlocks, ToiletKey in the backpack) once per run for a 100+ character it sees as locked; READ it after the next start to learn why (no `arcanetoilet` in the session? key needed? pending unlock not 32/1?). Open: the reward really needs only 1 free slot according to the user (0 free was the block, 1 was enough), the 2-slot rule (docs/expeditions.md, seen at 14/15) may be too strict.
**2026-11-02 later (Pjotr, user checked in person: toilet unlocked and never used, the "Strength gem" was a freshly mined gem the bot sells anyway):** `toilet::candidate` throws an epic only with a FULL backpack or in the event, so a character with 1 free slot never used the toilet while the Tavern waited for 2. New `toilet::free_slot` (called in `potions::make_room_with` before `last_resort_epic`): throws a spare epic (within the day limit 1 / 2 in Tidy Toilet Time) when room is needed. NOT in a release yet. Open: with the daily throw used up the epic waits until tomorrow (toilet owns epics). Tests pass.
**2026-11-02 (Pjotr stuck in the Tavern, fix NOT in a release yet):** Pjotr held 14 epics + 1 free slot; the expedition reward needs 2 free slots, but `last_resort_epic` gave an epic up only with NO free slot, so `[tavern] The reward needs 2 free backpack slots and none can be freed` repeated since 15:26 (forever, even after midnight). Now `last_resort_epic(gs, need)` / `potions::make_room_with(session, need)`: the Tavern passes 2, everything else 1. Today he has 0 dismantles left, so the epic is dismantled at midnight (waiting rule unchanged); needs a release build, the user restarts the bot.
**Release built 2026-11-01 18:34** (toilet unlock 32/1, gold-only epics, witch without the price cap, Arena Manager, battles, free beer). **2026-11-01 (toilet unlock, to verify live):** the toilet is a pending unlock `32/1` (user capture, from level 100; `40/1` beside it is unknown), the game client answers it with `UnlockFeature`, then `arcanetoilet:1/0/0/60` arrives (aura 1, mana 60). The bot never sent it; now `toilet::run` accepts 32/1 (whitelisted in `safe.rs`) and logs `[toilet] Locked at level N: ...` once per run for a 100+ character whose toilet is still locked. NOTE: my earlier claim "no key, the bot must call ToiletOpen" is UNVERIFIED; the ToiletKey is a separate story. Watch the log for `[toilet] Unlocking`.

**2026-11-01 (inventory starvation + forced epics, release built 2026-11-01 20:37):** `inventory::manage` equips at most once per slot per pass (an unjudgeable pair can no longer eat the 30 actions and starve the sales); `make_room_with` always tries the Blacksmith socket swap before giving up an epic; an epic is still only given up when NO slot is free (so one per full backpack by itself). Alert text of `expedition-backpack` no longer claims only epics are left.
**2026-11-01 (weapon swap loop, NOT in a release yet):** Pagan swapped two weapons 1361× today (`inventory::compare` divided the damage gain by the worn weapon's damage -> both directions positive); the stuck inventory pass left a full backpack and caused the "expedition needs 2 free slots" alert #33 (19:07, resolved itself at 19:12 once the loop stopped). Fixed by judging both weapons against their mean damage, test added; needs a release build (the bot must exit first). Other characters with a gem weapon may have looped too: check `grep -c "equipping Weapon" roster/*/logs/inventory.log` per day.
**2026-11-01 (gold-only epics + alerts, NOT in a release yet):** `shops::epic_purchase`: an epic that costs only gold (no mushrooms, not legendary) is bought whenever affordable, worn or not (cheapest first, up to 4 per pass; an affordable one also triggers a late re-pass); before, only upgrades were bought and other epics were just announced. Toilet check: only TestChar1 (lvl 116) has it open and flushes; Chlamydie, Filminy, Novotne, Mimimimi11 etc. (lvl 105+) have `mana_total` 0 = toilet NOT OPENED (`ToiletOpen` needs a ToiletKey, not automated), so their epics pile up in the backpack. Alert #26 (Novotne "coto???"): the running exe is from 2026-10-27, older than the commit removing the 10 000 g witch price cap, so the Belt enchant (10 523 g+) is refused as "not whitelisted" until the next release build.

**2026-11-01 (leftover 20 min Thirst for Adventure):** most characters sat at exactly 20:00 on a City Guard shift (daily counter 100/320). User: 25-min expeditions do NOT start with 20 min; the 20 min are probably the free belt beer. Removed the `min(BEER_ALU_SEC)` cap in `tavern::choose_expedition_with`, `tasks::beer_justified`, `log_beer_state` (NOT in a release yet). Open: `tasks::free_beer` drinks with 100 already consumed, so its 20 min are wasted if every offer costs more than 20 - consider drinking only when an offer fits thirst+20.

**2026-10-31 (Arena Manager + Boots, NOT in a release yet):** `src/idle.rs` buys the cheapest Arena Manager upgrades (`docs/idle.md`; it was never implemented before, hence the piling dollars); the witch no longer enchants Boots (`witch::SKIPPED_ENCHANTS`, enchant 41).
**2026-10-31 (battles + free beer; in the release built 2026-11-01 18:34, running; first pass 18:39 worked: Demon Portal + guild Portal "done" on several characters, guild pet refused with "group need a pet"/"come back tomorrow"):** `src/battles.rs`: Demon Portal, guild Portal and guild pet vs. hydra once a day (`docs/battles.md`); `tasks::free_beer` drinks the Belt enchant's free first beer (watchdog allowance 0). Witch price cap removed.
**2026-10-31 (alerts review):** `mission-mismatch` for the unmapped "Gone With the Wind" mission (Unknown, raw 191/192/193/1019): Leafbold brings +20 (not +10) when the poster 1019 was picked; `tavern::expected_now` now adds the extra +10 when >= 3 unnamed items are held. NOT in a release yet, to verify: no more Unknown mismatch alerts. Witch gold cap REMOVED (user 2026-10-31, `safe::custom_allowed` only needs an affordable announced price): the Belt at 10 913 g was refused on TestChar1/Mimimimi11/Novotné. The Belt (Thirsty Wanderer) free beer is verified by the user (first beer of the day, +20 min Thirst for Adventure, no mushroom) but NOT implemented yet (docs/witch.md phase 5).
**2026-10-30 (weekend events, user):** Fantastic FF, TTT, ESSE, Forge FF, AoAA, DoDS, WD, Black Gem Rush. All in `docs/events.md`; only Black Gem Rush is new (nothing to do, Gem Mine from level 125). Forge FF / WD / DoDS details refined from the user. Nothing coded. Watch: first live toilet use (2 epic sacrifices), dismantles counting down from 15.

**2026-10-27 (scrapbook hunt):** `SCRAPBOOK_PAGES` 10 -> 20, power ratio 0.8 and no level limit (scrapbook hunt only) because 98.7 % of the scrapbook searches found nobody (analysis in `docs/scrapbook.md`). NOT in a release yet; compare the "no clearly weaker opponent" share in `hunts.log` after the next release.

**2026-10-27 (Weapons tab):** every weapon swap is logged to `roster/weapons.jsonl` and shown in the app tab "Weapons" (old/new icon with gem, damage and stat change), `docs/weapons.md`. NOT in a release yet, not seen live. **Release built 2026-10-27 01:29** (mission table fixes: Build A Friend +10, Gone With the Wind Leafbold +10; the user starts the bot). **2026-10-27 (bell alerts walked through with the user's notes):** Build A Friend completion bonus is +10 (was +5; Sanek, Wecros, Chlamydie all +5 over), Gone With the Wind Leafbold +10 completion modelled in `expected_now` (PajaRizz, Pjotr, TestChar1); the backpack-full alert (TestChar1, below lvl 100) was the locked-toilet bug already fixed 2026-10-26 22:49. Tests green; NOT in a release yet. Notification `mission-mismatch` ids 4,7,8 can be marked resolved. **Release built 2026-10-26 23:02** (pets: first three of each habitat hunted). **2026-10-26 (pets):** `petcatch` hunts the first three pets of each habitat (Ocodile etc.) – they were filtered out by the dungeon counter, `docs/pets.md`.

**Release built 01:24 2026-10-26 (fruit_idx learning, shared feeding-off; the user starts the bot).** **Release built 00:24 2026-10-26 (feeding reload + response log; the user starts the bot).** **Release built 00:11 2026-10-26 (shared pet PvP data set roster/pets_pvp.jsonl; the user starts the bot).** **Release built 00:02 2026-10-26 (pets feeding fix, strongest pet fights, dungeon rotation, Pets chart start; the user starts the bot).** **Release built 23:38 2026-10-25 (Pets tab, Charts Pets, chain egg first, guard while waiting for a pet window; the user starts the bot).** **2026-10-26:** app "Pets" tab (chain per habitat per character, `docs/controls.md`), NOT in a release yet, never seen live. Mimi FeedPets quest open: probable cause 0 fruits for her chain habitat (Light #3); user decided 2026-10-26: NEVER feed pets outside the chain, the quest stays open.
**2026-10-26 01:05:** feeding works only for Shadow (idx 0); other habitats need the right fruit_idx -> learning by trying 0..=5 (`roster/pets_fruit_idx.txt`), NOT in a release yet, see `docs/pets.md`.
**2026-10-26 00:20:** feeding "changed nothing" on Novotné (pets 23, 62, idx 1-4); fix attempt: reload after a feed + log the response, NOT in a release yet, see `docs/pets.md`.
**2026-10-26:** shared PvP data set `roster/pets_pvp.jsonl` (all characters, one JSON line per pet PvP fight) for expected-vs-actual analysis; NOT in a release yet.
**2026-10-26:** dungeon fights rotate between near-best habitats, Pets chart lines start at the first PvP fight. NOT in a release yet.
**2026-10-26:** pets audit: dungeon fighter = strongest owned pet (not the main pet), see `docs/pets.md` "Audit"; NOT in a release yet.
**2026-10-25 late:** fixed pets feeding bug (a refused feed dropped the game state, later habitats read 0 fruits; `docs/pets.md`), NOT in a release yet (the running bot still has it).
**2026-10-26 (user):** chain egg first in rewards, City Guard shift while waiting for a pet window, Charts tab "Pets" (PvP wins). Details `docs/pets.md` "Changes 2026-10-26". NOT in a release yet.
**2026-10-25 (Arena Manager unlocked, lvl 105):** the idle game ("dollars", 10 buildings, prestige = runes) is unlocked, no unlock message seen. User captured Seat 1 -> 2 (6 dollars); decoded in `docs/idle.md`. NOT implemented, waiting for the user's strategy (what to buy, when to sacrifice, mushroom check of the merchant). CORRECTION: the merchant purchase was a Seat-only 2x upgrade, not a global boost; the 25-mushroom exception is revoked, nothing is bought at the idle merchant.
**Release built 18:01 2026-10-25 (toilet + guild pins; the user starts the bot). 2026-10-25 (toilet IMPLEMENTED, never seen live; `src/toilet.rs`, `docs/toilet.md`):** 1 sacrifice a day (gem), 2 in Tidy Toilet Time (epics), flush at mana >= cost; epics no longer sold/dismantled when the toilet exists. Guild pin: Chlamydie unpinned, Mrožik and Pagan (the weakest) remain pinned to Smietanka shakes (2 free slots). Earlier note: user captured throws, flushes and the wash of the Toilet of the Arcane Gods (level 105, Tidy Toilet Time): epic 50 mana (x2 in the event), gem 30, plain 25, potion 10; flush 60 mana = +1 aura (max 400) + random item; 2 throws/day in the event. Epics will go to the toilet instead of blacksmith/sale/witch. Decoded in `docs/toilet.md`, rule in precedents, NOT implemented (waiting for the user's go-ahead).
**2026-10-25:** expedition reward order: Arcane Splinters now above gold, Metal unchanged (`tavern::choose_reward`). NOT in a release yet.
**2026-10-25 (feeding):** `feed_one` tries `fruit_idx` = habitat index (offset 0, verified on TestChar1) first, offset 1 only as fallback, and logs `[pets] Feed of pet ... changed nothing (...)` instead of failing silently. Novotné (Light #3, Fire #2) had NO `Fed` line and no `pets_feed_idx.txt` yet: check after the next release. Sanek got Pets unlocked by hand (user).
**2026-10-25:** pets: `[pets] Not feeding <habitat> pet ...` logs (once per pet and day) why a chain pet below target is not fed (0 fruits / refused today); the pinned guild was not in the quick-join list for Mrožik/Pagan/Chlamydie (full or unlisted, still retrying).
**Release built 2026-10-26 22:49** (toilet fix + toast). Fixes 2026-10-26: locked toilet counted as unlocked (14 epics stuck in TestChar1's backpack, `docs/toilet.md`), toast + button feedback for "Smietanka slot free".

**Release built 2026-10-26 20:09** (bell + Smietanka slot button, both still to verify live).

**2026-10-26 (bell):** notifications in the app (`src/alerts.rs`, `docs/alerts.md`): 🔔 + counter, Czech texts, note box per alert (`roster/notifications.json` – READ the notes when the user says "let's go through the alerts"). Replaces the stuck popups. NOT in a release yet, never seen live. Open: more sources (uncertain expedition choice, unplannable Gleeman tasks).

**2026-10-26:** app button "Smietanka slot free" (`control::pin_lowest_level`, `docs/controls.md`): pins the lowest-level running character outside the guild and wakes the loops. NOT in a release yet, never seen live.

**2026-10-24 late:** guild pin (Mrožik, Pagan, Chlamydie -> Smietanka shakes, `docs/guild.md`); `pets::feed` refreshes the state and logs the fruit stacks when all are 0 (Novotné had chain pets Light #3 / Fire #2 but no `Fed` line: verify in the next pass). NOT in a release yet.
- **Pets unlock found (2026-10-24, user captures, NOT in a release yet):** the pets wait as pending unlock `20/1` at login (`unlockfeature:20/1/`); the bot never sent it (only 30/5/9 were accepted). `pets::unlock_pets` + `safe.rs` whitelist `UnlockFeature 20/1`. After the next release restart watch `[pets] Unlocking Pets` / `Pets unlock sent`. Details `docs/pets.md` "Pets unlock decoded".
- **Pet PvP implemented (2026-10-24, user, NOT in a release yet, never seen live):** `pets::pvp` (after the feeding, 15 min apart, one fight per habitat and day, weakest habitat with ratio >= 1.2 else sacrifice the weakest; type bonus once the day element is learned from the first fight). Whitelisted in `safe.rs` with `pet_pvp_ok` (free timer, the offered opponent, unused habitat that owns a pet). Look at `[pets] PvP ...` lines and `roster/<char>/logs/pvp.log`; calibrate `PVP_WIN_RATIO`. Details `docs/pets.md` "Pet PvP IMPLEMENTED". Habitat dungeon fights stay event-only (Assembly of Awesome Animals runs this weekend: a release restart before the evening would not hurt, but the bot already fights hourly in the event).
- **Captures 2026-10-24 (user):** dismantle counter verified (counts down from 15 in the event, +1 task point each; `docs/blacksmith.md`), and a lost pet PvP fight (Earth vs Water, 2:3, honor -66; `docs/pets.md`, not decoded further).
- **Epics wait for midnight (2026-10-24, user, NOT in a release yet):** level 90+, backpack full of epics and no dismantles left today -> `last_resort_epic` sells nothing, Dungeons pause (log `waiting for midnight`), the next day dismantles the best epic. Upgrade syntax captured in `docs/blacksmith.md` (not automated).
- **Witch enchant list corrected (2026-10-27, user, docs only):** Boots = Metal Detector Boots (+10 % metal), Talisman = Arcane Magnet (+10 % arcane splinters and game of dice); weapon and gloves enchants also work on companions (Tower); belt free beer must be the 1st beer of the day; every "from quests" also covers expeditions (`docs/witch.md`).
- **Blacksmith phase 1 (2026-10-24, user, NOT in a release yet, never seen live):** `src/smith.rs`, `docs/blacksmith.md`. Level 90+. A plain item that would be sold goes to the witch (her type), else is DISMANTLED when `dismantle_reward().arcane > 0`, else sold; the forced free-slot epic sale dismantles the epic with the most splinters instead (backpack only). Server `dismantle_left` decides, a refusal stops it for the day. `safe.rs` whitelists only `BlacksmithAction::Dismantle` on a backpack equipment item. Resources are only collected (no upgrades, user: "zatim jen sbirat"). Live check: `[smith] Dismantled ...` lines (`as predicted` / `MISMATCH`), watch the `dismantles left` counter and that no loop starts when it hits 0.
- **Pet catching in the Tavern (2026-10-23, user, NOT in a release yet, never seen live; weekday = calendar day, Monday 03:00 = Monday night, user-confirmed):** `src/petcatch.rs` holds the 100 catch conditions (`docs/pet-conditions.md`). (1) `tavern::choose_expedition` prefers an expedition whose locations include a catchable missing pet (conditions at the start and half an expedition later; egg flag ranks higher); logs `[pets] Hunting: ...`. (2) `choose_reward`: egg of hard chain pet > mushroom > easy chain egg > fruit > other new egg > gold > ...; logs `[pets] Egg offered: <pet> ... expected [...]` = the line to verify the conditions with. (3) `pets::tavern_wait` (main loop pauses the Tavern like the guildless pause, `schedule` wakes at the window): no missing pet catchable now, one later today with room until midnight -> keeps the Thirst for Adventure (night + only Day pets -> 06:00), log `[pets] No missing pet can be found now`. (4) `pets::unlock_new` sends the free `UnlockFeature 21/<pet id>` after an egg (whitelisted in `safe.rs`; UNVERIFIED that it makes the pet ours, look for `[pets] Pets collected a -> b`). Night = 18-06 is user-confirmed (16-18 neither). Assumptions to check live: meteorological seasons, weekday = calendar day, Pentecost/HoF/shop/Gem Mine pets are `Manual` (never planned).
- **Release built 2026-10-23 (after the events talk):** everything marked "NOT in a release yet" up to the pets commits (feeding + event-only habitat fights, gem farming from level 80, free backpack slot, witch fixes) is in. The user starts the bot. Watch `[pets] Fed` / `FEED MISMATCH`.
- **Weekly events listed (2026-10-23, user; rules in `docs/events.md`; pets work may resume):** state, user decisions (Tavern pet priority, PvP facts) and the list of what I still need from the user are in `docs/pets.md` "STATE OF THE PETS IMPLEMENTATION". Next: Tavern pet preference, then PvP.
- **Pet habitat fights only in the event (2026-10-23, user, NOT in a release yet):** `pets::fights_allowed` = server event "Assembly of Awesome Animals"; feeding unchanged. `fruit_idx` still self-verifying; the pet PvP capture is in `docs/pets.md`.
- **Pets phase 2 (2026-10-23, user, NOT in a release yet):** `pets::run` (after `observe`, before guild/Arena): FEEDING first (main pet of each habitat = highest owned chain pet, fed one fruit at a time up to its chain target level; leftover fruits stay in stock; pets outside the chain never get fruits), then the hourly habitat dungeon fight (`FightPetDungeon`, `use_mush: false`, habitat with the best own-level / next-enemy-level ratio; a loss is fine). `safe.rs`: `PetFeed` (owned pet only) and `FightPetDungeon` (`Cooldown::PetDungeon` from `gs.pets.next_free_exploration`, = `characterstatus` idx 20) whitelisted. `schedule.rs` wakes up for it. The `fruit_idx` offset (habitat index + 1 or + 0) is learned and verified on the first feed (`roster/<char>/pets_feed_idx.txt`; a mismatch writes `pets_feed_off.txt` and stops feeding). Unseen live: check `[pets] Fed ...` / `[pets] Habitat dungeon ...` lines. NOT done yet: Tavern fruit/egg/location choice, pet PvP, catching logic. See `docs/pets.md` "Phase 2".
- **Witch enchant whitelist fix (2026-10-22 night, NOT in a release yet):** Filminy/Chlamydie enchant was refused ("not whitelisted") because the check trusted sf-api's witch price; it now also accepts the price of the raw `witchshop` (`docs/witch.md`). Pets: still read-only (`src/pets.rs`); no bot character has pets yet (no `pets_raw.txt` anywhere, TestChar1 lvl 75 is the closest), feeding/fights NOT implemented because `fruit_idx`, the explored counter index and the cooldown field are still unproven (`docs/pets.md`).

- **Gem farming from level 80 (2026-10-22, user, NOT in a release yet):** mine runs whenever idle (gold = search price only), a new gem replaces a worn one when `inventory::socket_gain` is positive, else it is sold at once. `docs/fortress.md` "Gem farming". Together with the free-slot epic rule it is the next release.
- **One free backpack slot always (2026-10-22, user, NOT in a release yet):** epics no longer wait for a backpack "full of epics"; `last_resort_epic` sells the most expensive epic whenever no slot is free (after gem, potion, kept-item steps), and `dungeons::run` frees a slot instead of skipping. Reason: main potions/gems need a landing slot to speed up levelling toward the toilet (lvl 100). `docs/inventory.md`. The forced epic sale picks the best payout: 2x price when the epic is of the witch's type of the day (cauldron, docs/witch.md).
- **PC slept 01:43-11:56 (2026-10-21, user: "many characters still have Thirst for Adventure at noon"):** Windows Modern Standby (idle timeout, then battery austerity) froze the whole bot for ~10 h; on wake `sessionid invalid` -> relogin, and the 11:57 guild check let Sanek/Wecros/TestChar1 leave for a guild that had filled up meanwhile (`no matching join slots` / `cannot do this right now`), so they were guildless for 5-10 min until the 5-min retry (Sanek -> The Circumcised, Wecros -> Serpent Spawn, TestChar1 -> German Elite; all rejoined by 12:08). Fix (NOT in a release yet): `app::keep_awake` = `SetThreadExecutionState(ES_CONTINUOUS | ES_SYSTEM_REQUIRED)` on the message-loop thread (needs windows-sys feature `Win32_System_Power`). Could still lose to a lid close / battery saver; check Power & battery > Sleep settings if it recurs. Smietanka shakes (3 free slots) never appears in the quick-join list for other characters (own guild row "list None"), so the bot cannot rejoin it by the list.
- **Release built 2026-10-22** (guild totals +10 x data[8], Hall of Knights cap 9). The user starts the bot. Live checks: `[guild] Own guild totals` for Smietanka should read ~697/720, nobody leaves it for FF15; `[fortress] Upgrading the Hall of Knights 8 -> 9`.
- **Hall of Knights cap 9 (2026-10-22, user):** `HOK_MAX_TARGET` 8 -> 9 in `src/fortress.rs`, not in a release yet (same release as the guild totals fix).
- **Guild totals (2026-10-22):** root cause found: the own total needs +10 x data[8] (Smietanka 477+220 = 697, 500+220 = 720 = the game); fixed in `lookup_totals`, NOT in a release yet (build + restart needed, then characters should stop leaving Smietanka). See `docs/guild.md`.
- **Pet catch conditions (2026-10-21, user):** `docs/pet-conditions.md`, all five habitats done; the sfporadnik table is dead. All five habitats user-verified 2026-10-23.
- **Pet egg reward rule (2026-10-21, user):** hard-to-get chain pet egg > mushroom > other egg > rest; recorded in precedents + pets.md, NOT implemented (need to decode the Egg reward type in `expeditionstate`).
- **Gullps fed once (2026-10-21, user capture):** Gullps (id 62) lvl 2, fed-today counter at index 109+id; fruit_idx still unproven (needs a before/after pair of `resources`). See `docs/pets.md` "Capture ... after feeding Gullps".
- **Pets finding (2026-10-21, user):** only the first 3 pets of a habitat are pre-unlocked and catchable in expeditions without a dungeon win; later ones are shadowed until beaten. The sfporadnik catch table in `docs/pets.md` is WRONG (locations mismatch), do not use; real locations come from the user (Tinck+Smaponyck Maerwynn, Ocodile Black Water Swamp, Gullps Magmaron). Open: pet-location rule in `tavern::choose_expedition`?
- **Pets captures 2026-10-21 (user):** decoded fruits (`resources` 12..16), feeding, `petsSave` tail (opponent 242, rank 244, honor 245, explored 249..253), and that ONE habitat dungeon fight gave +240,784 XP (20 % of lvl 76) and +1199 g, 1 h shared cooldown; details in `docs/pets.md`. Next: decode the cooldown field, then whitelist `PlayerPetFeed` / `PetsDungeonFight` (use_mush false) and automate the hourly fight (needs the user's go-ahead).
- **Pets phase 1 (2026-10-21, NOT in a release yet):** the main character unlocked Pets (5 pets, level 1). `src/pets.rs` only reads: raw `ownpets.petsSave` -> `[pets]` log line + `roster/<char>/pets_raw.txt` on change. sf-api drops the pets state while `rank` = 0 and its tail indexes look shifted (see `docs/pets.md` "First capture"), so the next step is decoding the tail from the log, then fruits/feeding.
- **Release built 23:42 2026-10-20** (login retry after a server hiccup, guild: own totals from list + GroupLookAt, spare-slot race guard, no avoid for left guilds + 12 h loop guard). The user starts the bot. Live checks: `[guild] Own guild totals` (list vs lookup vs UI: Smietanka should be 697/720), Pagan/Sanek back in Smietanka shakes, `Login failed, trying again` lines.
- **Guild: no avoid for guilds we left + loop guard (2026-10-20, user, NOT in a release yet):** `LEFT_AVOID` removed (a failed switch could not go back for 24 h); instead `MIN_SWITCH_GAP` = 12 h after a switch that really landed (`guild_switched.txt`), on top of the margin 20 measured on the same numbers, so arrive-leave-arrive-leave cannot happen; kicked (7 d) and join-slot-refused (12 h) guilds are still avoided. Guild ranking unchanged: best weighted bonuses (3x Instructor + 2x Treasure) wins. The stale 24 h "Smietanka shakes" avoid entries were deleted from the roster files by hand.
- **Guild: own totals (2026-10-20, NOT in a release yet):** cause of the 22:47 mass switch: Smietanka shakes is Treasure 697 / Instructor 720 / Knights 419 in the game, but the `ViewGuild` member sum gave 556/491 and the login cache 500/491. User-pasted `GroupLookAt` of KGB (9/11/0 in the UI) shows the totals are `data[6] & 0xFFFF` (Treasure) and `data[7] & 0xFFFF` (Instructor) of `othergroup.groupSave`, and sf-api's member columns are SHIFTED on this server (treasure block at 210, instructor at 256, ranks 306, levels 64, not 214/264/314), so its member sum is wrong. `guild::run` now takes the higher of the own guild's quick-join row and the raw lookup (`lookup_totals`), logs both (`[guild] Own guild totals`), and stays when neither is readable; compare the log with the UI after the next release. Race guard: leave only for a guild with `members + slots claimed by our other characters + 1 <= 50` (`LEAVE_SPARE_SLOTS`). No pin (user: Smietanka is simply the best accessible so far).
- **Login retry after a server hiccup (2026-10-20, NOT in a release yet):** `Loading the character failed: sessionid invalid` right after login ended a character for good (Sanek, TestChar1, Wecros stopped ~15:20 until the 22:43 start_all). `main::run_character` now retries transient login errors (sessionid / cannot connect / empty response) after 2, 5, 10, 15, 20, 30 min; wrong credentials / unknown character still stop. Open: Květoš/Novotné logs silent 22:29-22:43 after a gems "Could not communicate" (unconfirmed why).
- **Pets briefing (2026-10-20, user):** mechanics, fruit chains and priorities in `docs/pets.md`, plan in `docs/todo.md`; nothing implemented. Unlock for the main character after midnight (lvl 75 + one expedition); then capture `gs.pets` and verify the open questions. sf-api 0.4.4 supports everything (commands not yet whitelisted in `safe.rs`).
Updated: 2026-10-16. Rewrite after every bigger change.
- **Release built 00:08 2026-10-19** (everything since 13:32 on 10-18: Witch TODO, bugs.md trimmed, guild.log + avoid kicked guilds, Laborers' Quarters before the Academy, worn gem vs empty socket + weapon gem x2, secondary attributes 2 %, new expedition choice). The user starts the bot. Live checks: `guild.log`, `[gems]` lines, Tavern choices.
- **Expedition choice changed (2026-10-19, user, NOT in a release yet):** open travel task met by neither offer -> shorter; same tier -> best own success rate (journals) before length. `docs/expeditions.md`.
- **Secondary attributes weigh 2 % (2026-10-19, user; was 10 %; NOT in a release yet):** one constant `arena::SIDE_WEIGHT` used by Arena power, `weight()` (potions, attribute buying), item and gem values (`All` gem too). Tests adjusted. Effects: secondary-stat items/gems/potions lose almost all value; Arena opponent ranking changes slightly.
- **Worn gem vs empty-socket item (2026-10-18, user, Pagan, NOT in a release yet):** `inventory::compare` - an item with a usable socket is compared with the worn one WITHOUT its gems; no socket -> worn gem counts fully, a weapon gem double. See `docs/inventory.md`.
- **Guild join/leave loop guard (2026-10-18, user, Pagan was reported by a guildmate; NOT in a release yet):** `guild.log` per character, kicked guild avoided 7 days, own-left guild 24 h (`docs/guild.md`). Cause of Pagan's loop unconfirmed (log rotated): the kick+rejoin theory.
- **Fortress generic order changed (2026-10-18, user, NOT in a release yet):** after each new Fortress level the Laborers' Quarters come BEFORE the Academy (then Academy, Barracks to 4, Treasury, Gem Mine, next Fortress). The dictated PLAN up to Fortress 6 is unchanged (Academy 6, then Laborers' Quarters 6). `fortress::pick_generic`.
- **All coupon codes expired and removed (2026-10-18, user):** `roster/coupons.txt` is empty (header only), the level-50 codes are gone too. The coupon code itself stays for future codes.
- **Witch briefing (2026-10-19, user):** mechanics, enchant list and decisions in `docs/witch.md`, `docs/precedents.md`; nothing implemented. Decided 2026-10-19: gem items may go into the cauldron; the free first beer with an enchanted belt at day start is allowed (rule in witch.md, CLAUDE.md update at implementation). Verified: sf-api misparses the enchant list, parse raw witchshop (witch.md).
- **New TODO (2026-10-18, user): Witch (unlocks at level 66)** in `docs/todo.md` with sub-todos mechanics, throw into cauldron, enchant, juice. Plan only, nothing implemented.
- **Release built 13:32 2026-10-18** (gem holding: max 2 loose gems, always collect with a free slot and sell the worthless one at once, better tier replaces the weakest when the backpack is full). The user starts the bot.
- **Release built 13:23 2026-10-18** (shops right after midnight + repeat passes when gold arrives, fortress gold-starvation warning after 3 h; attribute prices from the server counter and the Gem Mine with one free slot were built earlier today). The user starts the bot.

- **Warning: fortress build starved of gold (2026-10-18, user, NOT in a release yet):** since the shops/spinning get gold right after midnight, `fortress::run` tracks (`GOLD_SHORT_SINCE`) how long the next build has waited for GOLD alone (wood and stone ready, not busy); after 3 h `stuck::fortress_gold_short` raises a popup + `roster/alerts.txt` line (once per 12 h per character) so the priorities can be reconsidered.

- **Shops right after midnight (2026-10-18, user, NOT in a release yet):** `shops::run` no longer waits for the Tavern: the day's full pass runs at 00:03 (after an `Update`), later in the day `best_upgrade` becoming affordable (gold from chests, City Guard pay, ...) triggers another full pass (at most every 20 min) and spare gold above reserve + next fortress build triggers the spin-only `respin`. Fortress keeps priority over spinning all day. Reason: the levels no longer jump during the day, so the new wares matter at midnight.

- **Release built 13:10 2026-10-18:** attribute prices read from the server counter `attribute_times_bought` (learned price per level beyond the table, no MISMATCH log, `roster/attribute_prices.json`); the Gem Mine collects a finished gem with ONE free slot (an unwanted gem is sold right after, the mine never stalls); the weapon swap loop fix and the gem slot weight are in too.

- **Release built 12:29 2026-10-18** (weapon swap loop fix, gem slot weight: socketed main/CON gems count fully, empty slot valued with the gem we need now). The user starts the bot; check Květoš's inventory.log for the swapping to stop.

- **Weapon swap loop (2026-10-18 03:57–, fixed in code, NOT in a release yet):** Květoš swapped two weapons (INT/LCK with a CON gem +144 vs STR/DEX with a DEX gem +142) ~2450 times (~300 an hour), stalling every Tavern round by ~5 min (expeditions took 2 h instead of 15 min from 04:08 on, the day's Thirst for Adventure was still not used up at 12:30). It started when the second weapon got its gem; it is in the OLD code (not caused by the 2026-10-18 changes). Cause: a socketed main/CON gem was IGNORED in the item's value but INCLUDED in the baseline build (`raw_totals`), so the worn weapon was always penalised by its own gem and the other looked better. Fix: socketed main/CON gems count fully (`value_core`), plus a weapon's damage uses the main total WITH that weapon (`total_with`). Needs a release; until then the loop continues.

- **Gem slot weight in item comparison (2026-10-18, user, NOT in a release yet):** Mrožik swapped epic gloves INT/CON/LCK +43 with a socketed CON gem +75 for +46-all gloves with no slot because socketed main/CON gems were ignored. Now `inventory::value_core` counts a socketed main/CON/All/Legendary gem fully (Luck/secondary stay replaceable) and `expected_gem` (what an empty slot is worth) is the loose gem with the best `gem_gain`, else a gem of the lacking kind (Constitution below 80 % of main, else main) as strong as the best worn one. Mrožik should swap back to the +43 gloves on the next inventory pass after a release.

- **Release built 11:54 2026-10-18** (potion downgrade fix: smaller replaces bigger active only with < 24 h left; everything above marked 'NOT in a release yet' from today is in). The user starts the bot.

- **Potions: "no potion downgrade" popup fixed + new rule (2026-10-18, NOT in a release yet):** the server refuses drinking a smaller potion while a bigger one of the same kind is active (overnight popup "UsePotion failed 10 times", Mimimimi11/PajaRizz/Filminy, the old Tight rule did it every pass). Now `potions::bag_action`: a smaller potion replaces the bigger active one ONLY when that has < 24 h left (`REPLACE_BELOW_DAYS`, user) by `RemovePotion` + drink (`RoomStep::Swap`); otherwise it is kept until the active one expires, sold only as a last resort. A bigger/equal potion from the backpack is drunk at once. Release built, the user starts the bot.



- **Gem holding: max 2 loose gems AND a free slot (2026-10-18, user, NOT in a release yet; replaces the "no cap" rule of 2026-10-16):** `gems::MAX_LOOSE = 2`. A finished gem is ALWAYS collected when a slot is free, then socketed or, if it is not better (Luck/secondary), sold at once (`trim_loose` sells the weakest above 2, secondary gems are sold on sight). Backpack completely full: a mined gem of a better tier replaces the weakest loose one, else it waits in the mine. Mining keeps starting regardless.
- **Loose gems go first when room is needed (2026-10-18, user, NOT in a release yet):** no active selling (the max-2 idea was dropped). `gems::free_slot`: socket a gem that has a place (worn item worse), else sell the weakest; `potions::make_room` tries it BEFORE potions/epics (works with any number of free slots, `inventory::spare_gem`). The no-epics Gleeman hunt (`hunt::ensure_room`) frees room ONLY this way, never with potions; if gems do not suffice it skips the task.
- **Release built 02:00 2026-10-18** (surplus attributes 20×; raw id 1019 known; loose gems first to go when a slot is needed; no-epics hunt frees room only with gems). The user starts the bot.


- **Gone With the Wind poster identified (2026-10-18, NOT in a release yet):** raw id 1019 = the mission's poster (+0, doubles the completion bonus +10 → +20); added to `KNOWN_UNNAMED_IDS`, no more popup. Details in docs/expeditions.md.

- **Surplus attribute floor 10× → 20× the shop reserve (2026-10-18, user, NOT in a release yet):** `tasks::SURPLUS_RESERVE_MULTIPLE = 20`; gold-bought stat upgrades without a task now start only above 20× the most expensive shop item (+ fortress needs). Release built, the user starts the bot.


- **No popup for epics (2026-10-16, user):** `shops::note` replaces `shops::alert` for epic drops (shops and backpack); log + `roster/alerts.txt` only. Needs a release rebuild. Stuck popups now exist (`src/stuck.rs`, docs/controls.md): 8 h without a real action, the same error 10x in a row, an unmapped encounter; compiles, 1 test, NOT in the release; watch for false positives.

- **Release built 21:16 2026-10-17** (gems: kept item put on first, gems only into worn items; event beer burst of 5 + beer.log; guild.log/guard.log; guild switch on fresh own totals). The user starts the bot. Live checks: beer.log + guard.log explain gaps, `[guild] Own totals`, `[gems] Putting on the item kept for a gem`.
- **Guild switch used STALE own totals (2026-10-17, NOT in a release yet):** Mimimimi11 left Smietanka shakes (really Treasure 652 / Instructor 680 in the game UI) for Kakoldersi because the cached `total_*_skill` from the login save said 500/478 (the other four showed 500/472 – each character its own old cache); the list numbers for Kakoldersi were right (UI shows Treasure/Instructor, 498/519 after joining = list 492/513 + Mimimimi11 6). Fix: `guild::fresh_own_totals` (ViewGuild on our own guild, whitelisted, sum of the members' levels = the list's measure); if it cannot be read the bot stays. Mimimimi11 has to go back by hand if wanted (the bot only returns when Smietanka beats Kakoldersi by 10/10 in the list). Log: "Own totals: cached …, fresh …".
- **Event beers in a burst + beer.log (2026-10-17, user, NOT in a release yet):** at 0 Thirst for Adventure during the Exceptional XP event `tasks::event_beer` drinks up to 5 beers in a row (5 × 20 min = the 100 min cap; fewer when the daily max, mushrooms or the cap run out; `BURST_LEFT` lets `beer_justified`/`safe.rs` accept beers 2–5, always reset afterwards; each beer is still one mushroom checked by the watchdog). `tasks::log_beer_state` writes `roster/<character>/logs/beer.log` whenever the reason changes why a due beer is not drunk (busy with City Guard, no mushrooms, no expedition list, "justified but not drunk in this pass"). Open: Filminy 10:35–13:53 and Novotné 03:28–06:58 gaps – read beer.log + guard.log after the next release.
- **Gems go ONLY into WORN items (user 2026-10-17):** the old "socket into a stored backpack item" move never worked (Filminy CON 124 stayed loose, its worn epic chest plate empty; TestChar1 5 loose gems + 3 empty worn slots; the failure blocked all socketing for the day). `gems.rs` now puts the kept item ON first (Command::Equip, the old item goes to the backpack and is sold by the inventory logic), then socket the gem into it. NOT in a release yet; watch for "[gems] Putting on the item kept for a gem".
- **City Guard journal (2026-10-17, NOT in a release yet):** `roster/<character>/logs/guard.log` (never trimmed) records shift start/finish/pay. Reason: Novotné had a 3.5 h Tavern pause 03:28–06:58 with no `[guard]` trace left (progress.log keeps 100 lines); the user did nothing by hand then, so the cause is OPEN – check guard.log next time. Otherwise Novotné and Mrožik expedition durations/gaps were equal.
- **Release built 11:56 2026-10-17** (trainer rules: gem socket bonus in item comparison, free sockets before Luck replacement, kept smaller potions with Pressure, trainer mirror = real code); the user starts the bot. Live checks from the previous entries are still open.
- **Release built 23:10 2026-10-16** (everything since 21:41: gem holding without a count limit, items compared without gems, main/CON balance in items and gems, attribute buying 100:80:40, server-driven events without weekday check, guild skills 6/6, empty gem ring + smaller gem marks in the app, Why-up fix); the user starts the bot. All "NOT built into release" notes below are resolved by this build; the live checks listed there are still open.

- **"Why up" +1100 % helmets fixed (2026-10-16, user asked "are we counting right?"):** no, the snapshot's `v` came from `inventory::value`, which credits an item with an EMPTY gem slot with the best loose gem in the backpack at snapshot time (Filminy's helmet DEX +50 = 184 instead of 50, the day before 8.9 → +1967 %). Snapshots now use `inventory::value_as_worn` (socketed gem counts, empty slot = 0). Days already written keep the phantom `v` (the % of those days stays wrong; only new snapshots are right). Compiles; needs a release rebuild.

- **Gem marks in the app shrunk (2026-10-16, user: too big):** the user meant the gems socketed in WORN items (paperdoll `.pdslot`, 56 px item sprite): `.pdslot img` (56 px) and `.bslot img` (100 %) out-ranked `.gemmark`, so the mark was as big as the item; selector is now `.bslot img.gemmark,.pdslot img.gemmark`, 12 px. `app.html` is `include_str!`ed, so it needs a release rebuild.

- **Empty gem slot circle in the app (2026-10-16, user):** `roster::gem_json` now returns `{"empty": true}` for an item with an empty gem slot (null = no slot), `app.html::gemMark` draws a small empty ring in the corner + tooltip line "Gem slot: empty". Shows on worn items and backpack items; days/`now.json` written before the rebuild still say null for empty slots until the next snapshot. Release built, the user starts the bot.

- **Gem holding rewritten (2026-10-16, user, after PajaRizz skipped a dungeon with a full backpack: 4 loose Luck gems + epic belt in 7 slots; the `Inventory full` line is only in the rolling 100-message log, so the exact time is unknown):** no limit on held gems, but one slot always stays free. `gems::run` collects with ≥ 2 free slots, or with 1 free when the gem is needed (empty/worse socket on a worn item, `inventory::waiting_for_gem` = an item in the backpack waits for a gem, Gleeman gem task), and afterwards sells the weakest loose gem if the backpack ended up full (`sell_unplaced_gem`). Compiles; NOT built into release, not seen live. Open idea (not done): write `Inventory full, skipping the fight` into `notes.log` so it survives the log rotation.

- **Events are read from the server only (2026-10-16, user):** the manual Events tab was built and removed again. `tasks::event_active` = in the server list + `ends` in the future, NO weekday check any more (beers stop by themselves when the server stops announcing the XP event, any day). Open: whether a long-running session refreshes the `events` list (a new event may be noticed late; ended ones are caught by `ends`). Compiles; NOT built into release.

- **Items are compared without gems (2026-10-16, user):** `inventory::value_in` ignores socketed gems except Legendary/All ones, empty slots count nothing (`Gems::Rare`); the dashboard `v` keeps socketed gems (`Gems::Socketed`). `keep_candidate` now only keeps an item for a gem when the worn item has no gem slot. Effects after a release rebuild: stored epics that win on stats (Filminy gloves 46/46/46, Mimimimi11 amulet 40x5) get put on at the next inventory pass and the swapped-out non-epic item is sold WITH its gem (a temporary dip until new gems arrive; swapped-out epics stay in the backpack). Compiles, 84 tests pass; NOT built into release, not seen live. See `docs/inventory.md`.

- **Main/CON balance in item and gem values (2026-10-16, user):** new `src/balance.rs` (`BALANCE_STRENGTH = 0.25`, `CON_TARGET = 0.8`, one place to calibrate, 0.0 = off); `inventory::value_core` judges items on the resulting (main, CON) pair (raw numbers, no potions), weapons too; `gems.rs` orders non-weapon gems by `inventory::gem_gain`. 4 new tests, 88 pass; NOT built into release, not seen live. Potions and bought attributes deliberately keep their fixed weights (user: attribute buying stays at 100:80:40 – Luck 0.4 only for buying, `attributes::BUY_LUCK_WEIGHT`; compiles, not in the release yet). ⏳ After the rebuild compare the next `inventory.log` decisions of Mimimimi11 (1582/823) and Filminy with the old ones; see `docs/inventory.md`.

- **Guild skills 6/6 (2026-10-16, user, one-time mushroom exception):** `guild::six_bonuses` buys Instructor and Treasure 5 → 6 (500 g + 2 mushrooms each) once per character and skill; `safe.rs` + watchdog allow exactly that price; Pet never. Compiles, tests pass; NOT built into release, not seen live. See `docs/guild.md`.

- **Release built 21:41 2026-10-16** (guild check every 15 min during Exceptional XP + top-of-list log); the user starts the bot.

- **Guild check every 15 min during Exceptional XP + `Top of the list` log line (2026-10-16, user):** `guild::XP_EVENT_CHECK_EVERY`; needs a release rebuild (bot must be exited first). See `docs/guild.md`.

- **Release built 20:11 2026-10-16** (gems: weapon first, Assassin bare-hands experiment, free-article check hardened); the user starts the bot.

- **Weapon first for gems (2026-10-16, user, before the release):** `gems::weapon_socket` – the worn weapon gets the strongest main/All/Legendary gem, else Constitution, replacing a weaker one (better tier or same tier with more power); see `docs/inventory.md`. Needs a release rebuild; untested live.

- **Shop catalog free-item check hardened (2026-10-16, user screenshot of the Mushroom Dealer catalog):** `daily::is_free_article` (sku FREE + price 0 + no `cost`); the catalog also holds Black Market items priced in mushrooms. Release built, the user starts the bot.

- **Assassin bare-hands experiment (2026-10-16, user asked):** `hunt.rs` now strips only the main-hand weapon on the first bare-hands win of an Assassin, measures the task progress after `Update` and logs `Assassin bare-hands test` (progress log + `hunts.log`); if not counted it strips both from then on. ⏳ needs a release rebuild and an open bare-hands task on Sanek (or another Assassin); then write the verdict into `docs/tasks.md` and hardcode it.

- **Fortress buddies confirmed (2026-10-16, user):** a `Counter-attack target Wecros` line where Wecros is one of our own characters is intended; no code change, recorded in `docs/fortress.md` + `docs/precedents.md`.

- **Secondary-attribute gems are sold automatically (2026-10-16, user, `gems::sell_secondary_gems`):** loose gems of tier 3 (not main/All/Legendary, CON or Luck for the class) are sold for gold at the start of every gem pass and are never socketed (`choose_socket` returns None for them; an old secondary gem in a socket can still be replaced by Luck/CON). Tests pass, NOT built into release, not seen live (look for `[gems] Selling the loose secondary-attribute gem`).
- **Items waiting for a gem (2026-10-16, user, `src/inventory.rs`):** (1) a worn item with a SOCKETED gem counts gem included; a new item without a slot that is not better is sold as before. (2) A new item with an EMPTY gem slot (weapon or own main/CON/LCK) is kept in the backpack only when, with the expected gem (loose one, else a main gem as strong as the best socketed one), it beats the worn item by at least `KEEP_MIN_GAIN` = 20 main-attribute points (was: any gain); a +2 item is sold. It is also not worn on a loose-gem phantom unless it wins by 20 over a worn item that stands on its own. (3) Only ONE item is kept (`keep_candidate`, best gain), and it is kept even when the backpack is tight (was: needed 2 free slots). (4) Backpack completely full and nothing else frees a slot: order in `potions::make_room` = potion → loose gem → `inventory::swap_kept_item` (puts on the kept item, sells the worn one with its gem; we are weaker until a gem comes) → epic. Compiles, tests pass, NOT built into release, NOT seen live. Also in this build: gem socketing fix above.
- **Gem socketing fixed (2026-10-16, user: Mimimimi11 held 4 STR gems while chest plate/amulet/ring/weapon had empty slots):** root cause in `gems::socket_backpack_gem` — after a socketing it checked "is ANY gem still in the backpack?" and then blocked all socketing for the rest of the day; with several loose gems the first success locked the rest (the CON gem in her gloves was the day's only one). Now: gems sorted best first (tier, power), each one placed on the best fitting socket (`choose_socket`, one gem per socket), success = backpack has one gem fewer, loops until no gem has a place. The phantom-gem valuation (empty slot counted with the loose gem, e.g. INT/LCK chest plate 145.6 vs epic 86) is transient once gems are socketed at once (it only counts while a loose gem exists). Compiles, tests pass; NOT built into release, NOT seen live — after a release rebuild watch for `[gems] Socketing …` lines on Mimimimi11 (4 gems → weapon, ring, amulet, chest plate), then the inventory pass should re-evaluate the epic breastplate/amulet.
- **Bewitched Stew cauldron (`Well`) corrected to +2 (2026-10-16, user confirmed; server checks always showed +2):** `src/missions.rs` + `docs/expeditions.md`; tests pass; needs a release rebuild. The strategy now sees the cauldron as a gain, not a penalty.
- **"Why up" epic/weapon texts (2026-10-16, user):** an epic/legendary now reads just `Epic: +56 %` / `Legendary: +56 %` (icon shows the item; "new" is implied). Weapon % is now the average-DAMAGE ratio (`46 → 66, +43 %`), not the `v` ratio: a weapon's `v` is computed against the weapon worn at snapshot time (ratio 1), so it hid the damage and only reflected side stats (Mimimimi11's 46→66 showed +18 %). Other slots: `v` ratio, where `v` = score in main-attribute-point equivalents (main 100 %, CON 80 %, LCK 27 %, others 10 %, + gem), so +538 % means the old item was nearly worthless (e.g. no main attribute/CON). Computed at render, so old days change too. Test passes; needs a release rebuild.
- **Release built 08:15 2026-10-16: Arena back to 10 XP wins, Academy XP collected normally again, HoK cap; the user starts the bot.**
- (older) **Release built 2026-10-16 (HoK cap), the user starts the bot.**
- **HoK above the Fortress level REFUSED (2026-10-16, `need higher building1`, Sanek/Chlamydie 07:58):** the Hall of Knights is capped at min(Fortress level, 8) (user: nothing above 8 for now; `HOK_MAX_TARGET`; needs a release build, the retry latch already stopped the spam).
- **Fortress build order + HoK (2026-10-15, user; release built 23:19):** `PLAN` = … Fortress 6, Academy 6, Laborers' Quarters 6; then missing buildings (Barracks max 4, Treasury up to the Fortress level, after Academy + Laborers' Quarters); each new Fortress level → Academy, Laborers' Quarters, rest. No resource buildings. Hall of Knights to at least 8 (unverified above the Fortress level). Smithy parked in `docs/todo.md`. Details: `docs/fortress.md`.
- **2026-10-16 later: expedition price is capped at 20 min (`BEER_ALU_SEC`, user: after a beer a 25-min expedition is still startable with 20 min; NOT verified live – if the server rejects it, the Tavern just stops);  `event_beer` now claims Gleeman chests right after the beer (needs a release rebuild).** **Release built 07:54 2026-10-16 with all weekend-event changes (user starts the bot).** **Weekly events (2026-10-16, user):** Fri 00:01–Sun 23:59. XP event beers IMPLEMENTED (`tasks::beer_justified`/`event_beer`, hook in `guard::run` after a finished shift); Gleeman beers abolished; gold event alone -> nothing. Needs a release build + watching `[tasks] Exceptional XP event: drinking beer`. Also coded 2026-10-16: (the Academy-XP doubling heuristic was REVERTED: it caused a collect on every pass) soldiers looked at every 3 min during Fantastic Fortress Festivity; Assembly of Awesome Animals / Days of Doomed Souls need no code. Guild checked every 2 h during XP/Gold events (and once at every start); a completely full backpack sells the loose gem, then the most expensive epic (`inventory::last_resort_sale`). Rumble for Riches: Arena prefers gold-paying opponents within the usual 10 XP wins (no extra fights: a loss costs gold). Other events: waiting for the user's list. See `docs/events.md`.
- **"Find a gem" task (2026-10-15, user, release built 23:19, the user starts the bot):** the gold reserve is lifted only when the task reaches a gold chest worth more than the search (`tasks::gem_task_wanted`); a finished search is collected at once and the loop wakes at its finish time. Mrožik's search (started 22:41) finishes 23:32 – chest 3 (13 p, 384.8 g) is unopened. See `docs/tasks.md`.
- **Loose gem valued by its real type (2026-10-15, user spotted Pjotr's STR items; release built 23:19):** `inventory::best_backpack_gem` replaces `best_gem_power`/`expected_gem`; before, a Strength gem +86 in a Necromancer's backpack made empty-slot items worth +86 like an INT gem (shop offers 503.7 → 589.7). Pjotr's equipped STR chest plate/ring have STR gems socketed earlier (stuck); the 3rd STR thing he holds is a loose Strength gem +86 and a Strength 15 % potion (potion stock of any type is by design, `docs/potions.md`).
- **Gem-slot rule tightened (2026-10-15, user; release built 2026-10-15, the user starts the bot):** `inventory::value_core` counts an empty gem slot only for weapons or items with main/CON/LCK of their own (`worth_a_gem`), and `gems::choose_socket` never sockets into side-stat-only gear. Five already-socketed side-stat items remain (TestChar1 chest, Novotné talisman, Pjotr chest+ring, Wecros gloves). Check `inventory.log` / `[gems]` lines after the next drops.
- **Release built 2026-10-15** with the quieter log, the fortress target-0 fix, the gem-slot rule and the gem-slot log text; the user starts the bot.
- **Item value includes an expected gem for an EMPTY gem slot (explained to the user 2026-10-15):** Wecros swapped the epic Amulet (STR+19 CON+19 LCK+19 = 39.3) for an Amulet STR+36 valued 74.0 = 36 + 38 (best gem 76 × `POTENTIAL_SHARE` 0.5); TestChar1 (Battle Mage, main STR) put on gloves DEX+30 valued 64.0 = 3 + ~61 potential gem over epic gloves 36.3; Wecros wears gloves INT+33 (3.3 + 38) over STR+24. The inventory log now prints `gem slot: none / EMPTY / filled …` per item. DECIDED (user 2026-10-15, option 3): empty slot counts only with a loose gem in the backpack (`best_gem_power` = loose gems only, no `POTENTIAL_SHARE`); tests pass; needs a release rebuild; watch Wecros/TestChar1 not swapping epics for slot items any more. Was: keep 0.5 of the best gem for an empty slot, or lower it / require a real gem in the backpack (a junk-stat item with a slot beats a real upgrade). Needs a release rebuild for the log text.
- **Quieter progress log (2026-10-14, user):** guild skips are one line with names only (no multi-line descriptions), no quick-join page lines, no `[check] Training … finishes` line, no `[hunt] … looking for an opponent` line; the hunt miss now reads `[hunt] <kind>: nobody suitable in the Hall of Fame right now (no clearly weaker player …)` (= the search found no clearly weaker player, for the scrapbook one none wearing items we lack; retried later). Release built, the user starts the bot.
- **Fortress raids never started: offered target id 0 (2026-10-14, found in the new error line):** Wecros, Pjotr, Novotné, Sanek, TestChar1 (the five with soldiers 3/3) had `attack_target` = 0 = nobody offered; `loot_of` did `ViewPlayer 0`, failed, and `military` aborted before counter-attacks or the free change of the opponent (`fortress.rs:401`). `fortress::offered` now treats 0 as none, so the flow continues to counter-attacks, the free `FortressNewEnemy`, then the sacrifice. `cargo check` ok; VERIFIED LIVE 23:09–23:19 (TestChar1, Wecros, Sanek, Novotné raid and win 2–3× each, 500–1560 wood + 150–500 stone per raid; Novotné sacrificed a soldier to get a new opponent). Release built 22:50 – was: check for `[fortress] No worthwhile opponent, using the free change` and a real raid. Open: why the game offers 0 (never had a target yet?) – if the free change does not bring one, look at the raw `fortress:` response.
- **Release built 2026-10-14 (22:10)** with the Why-up texts, the fortress target-look log and the hunt journal; the user starts the bot.
- **Hunt journal (2026-10-14, backlog package F):** `hunt::journal` writes every hunt attempt (kind, opponent, win/loss, for the scrapbook hunt `scrapbook before -> after`, or "no clearly weaker opponent") to uncapped `roster/<character>/logs/hunts.log`, so the scrapbook hunt success rate can be evaluated after a few days (progress.log keeps only 100 messages). `cargo check` ok; needs a release rebuild. Tab icons (package G) NOT done: `roster/assets/` has only item sprites (types 1–20, no gold/XP/mushroom/Hall of Fame/scrapbook UI icons) – need the user's decision where to get them (see `docs/todo.md`).
- **"Why up" texts (2026-10-14, user):** weapon = `30 → 46, +53 %` (no "damage"; the % is the item value `v` ratio, same as other slots); guild = `Joined Name (114.4%/124%/365)` = Instructor/Treasure bonus per member (total skill × 0.2 %) + the guild's Hall of Knights total (sum of members' knights; stored in `guild_bonus` as `instr/treasure/knights`, old snapshots show two numbers). `loot_of` logs `Looking at the target <id> failed` (TestChar1 `fortress.rs:399`, ViewPlayer error – read the id after the next build). TestChar1 chests verified claimed (20:49). Release built, the user starts the bot.
- **Release built 2026-10-14 (after the chest fix):** includes everything pending; the user starts the bot. Check TestChar1 `[tasks] Claiming` and the `[fortress] Error … (fortress.rs:NNN)` line.
- **Gleeman chests claimed at the top of every pass (2026-10-14, package H):** TestChar1's unopened chests were a control-flow bug – the Tavern branch in `play` `continue`s before `tasks::run`, so a character on expeditions never claimed. `tasks::claim_chests` (now pub) runs right after the state refresh. `cargo check` ok; needs a release rebuild; verify `[tasks] Claiming` on TestChar1.
- **Release built 2026-10-14 (night)** with everything pending: journal-based Arena wins for catch-up reports, dungeons per chart day, fortress error source lines, GUI package. After the start read the TestChar1 `[fortress] Error … (fortress.rs:NNN)` line.
- **TestChar1 soldiers full, no raids (2026-10-14, user):** its log shows only `[fortress] Error: something went wrong` once per pass and never a raid/"not worth" line, so the failing command probably stops `fortress::military` before it reaches the opponent check. Fortress errors now carry the source line (`fortress.rs:NNN`) to find the command; read it after the next release. Raid rules: `military` every 5 min per character, offered opponent only if loot >= 2x soldier cost per soldier, else counter-attack, 1-2 soldiers.
- **Dungeons on the chart-day card (2026-10-14, user report):** the card showed the live dungeon list for every day. `snapshot()` now stores `dungeon_list` in `days/<date>.json`, `write_dashboard` forwards it, the card reads it ("No snapshot for this day yet." for older days). Needs a release rebuild (the bot is running now; exit it first). Also still pending in that rebuild: the Arena wins fix for catch-up reports.
- **Correction (2026-10-14):** Pagan's 13.10. report was a catch-up written 00:05 on the 14th (bot was off over midnight), so the server counter was already the new day's. `write_day` now takes the Arena wins for the report date from the journal (`arena::xp_wins_on(date)`), max with the counter only for today. Needs another release rebuild (the one built earlier today has the wrong-day variant).
- **Release built 2026-10-14 (late)** with packages F/G/H changes (journal-based Arena wins, shorter tab/Why-up texts, tile timestamp, Windows autostart – the exe registers itself in HKCU Run on its first start, so start it once by hand). Check: TestChar1 `[tasks] Claiming`, autostart after the next Windows login.
- **Package H checked (2026-10-14):** gems are counted by the simulation and totals (source-verified). NEW finding: TestChar1 has 12 daily points but chests 1+2 unopened and no `[tasks]` lines in its log – see the open item in `docs/todo.md` (package H); verify after the next restart.
- **Package G done in code (2026-10-14):** tab labels renamed (Gold, XP, Dungeon, Arena, Hall of Fame, Shrooms, Power, Win Rate, Scrapbook), "Why up" shortened (`Joined the guild X (10%/20%)`, `+300 %`), snapshot time on the Characters tiles, Windows autostart (`app::ensure_autostart`, HKCU Run key written by the release exe only; characters still start only from `roster/switches.json`). Open: game icons for the tabs. Needs a release rebuild (exit the bot first).
- **Package F partly done (2026-10-14):** Pagan was NOT skipping the Arena – his 2026-10-13 `history.csv` row had `arena_wins` 0 because the server counter had reset; `Snapshot` now uses `max(fights_for_xp, arena::xp_wins_today())` (journal), row fixed by hand. HoF chart "day 6" dip = relative rank (other players grew faster), not a bug. Open in F: scrapbook hunt success rate (needs logs over time; hunts run every ~35 min after the 10 wins, no fight results counted yet). Release built, the user starts the bot.
- **History Power recomputed (2026-10-14, user):** every `roster/<nick>/history.csv` power column was lowered by 0.13 × that day's total LCK (day files: `attrs_total`; Day 0 and 2026-10-08 rebuilt from basis + equipment + Luck potions), backups `history.csv.bak-luck`, marker `power_luck_fixed.txt` (script ran once, local data). **The running bot still has the OLD formula: its 23:50 row for 2026-10-14 (and `now.json`) will use 0.4 until the release is rebuilt and the bot restarted – after the restart fix that one row by hand (−0.13 × LCK) if it was written by the old exe.**
- **Luck re-weighted + Assassin both hands (2026-10-14):** `arena::LUCK_WEIGHT` 0.4 → **0.27** (a measuring bug briefly gave 0.15; the user's +1 % crit = +1 % damage argument was right) (everywhere the power formula is used), `inventory::DAMAGE_WEIGHT` 0.75, Assassin weapon value = share of both hands (`docs/inventory.md`, `docs/precedents.md`). Tests pass (75); needs a release rebuild. Watch: Arena opponent choice with the new power, potions/attribute buying leaning less on Luck, Sanek's weapon decisions (`inventory.log`). CON stays 0.8, secondary 0.1 (user: no dynamic weights; gain < 1 %).
- **Weapon formula simulation check (2026-10-14, user asked):** `src/weaponsim.rs` (ignored tests) measured with sf-api's simulator: CON is worth 1.2 main points (formula 0.8), LCK 0.13 (0.4), secondary 0.15 (0.1), +1 % damage 0.7× the `damage_points` weight; calibrated weights predict swaps 98.5 % right vs 94.8 % (current) vs 86.5 % (old). Details `docs/inventory.md`. **OPEN: ask the user whether to switch the item value (inventory/shops/gems only, not the Arena power) to the calibrated weights**; the same finding questions the Arena-power weights used by potions/attributes (LCK 0.4 looks 3× too high).
- **Weapon comparison rescaled (2026-10-14, backlog package E):** `inventory::damage_points` puts weapon damage on the attribute-point scale so Luck/CON/secondary stats of a weapon finally count (`docs/inventory.md`). The gem-aware item value was already done on 2026-10-12. Tests pass; needs a release rebuild, then read `inventory.log` / shop weapon offers. Next open packages: F (log analysis: scrapbook hunts, Pagan's Arena, HoF chart day 6), G (GUI), H (monitoring, gems in snapshots).
- **Expedition reward order (2026-10-14, user, backlog package D):** `tavern::choose_reward` = mushrooms > gold > hourglasses > other >>> Fortress wood/stone; the leftover-expedition special case (hourglasses before gold) and `fortress_room` are gone. Tests pass; needs a release rebuild.
- **Potions fixed (2026-10-14, user):** `potions::bag_step` drinks a bag potion of the same type+size as an active target at once (extends +3 days, EL +7); backlog D "by design" verdict retracted. Release built, the user starts the bot.


- **Filminy was kicked from the guild BlueBerryYumYum (user 2026-10-14, evening).** The guild logic (`guild.rs`, quick-join list every 6 h) should join a new one on its own; check `[Filminy]` `[guild]` lines after the start.

- **Release built 2026-10-14 (evening)** with the 1–2 soldier raids and the unified loop timing (`schedule.rs`); the user starts the bot. After the start check: fortress raids with 1–2 soldiers, the `[tavern] … is due while waiting` lines, Arena/fortress not waiting for the expedition end.

- **Loop timing unified (2026-10-14, user chose option b, backlog package C):** new `src/schedule.rs` (`schedule::next(gs, expedition)` = nearest of Arena/hunts incl. scrapbook, Dungeons, City Guard, midnight, daily reward, report, duel round, fortress, expedition end). The main loop sleeps on it (max 30 min, min 60 s + jitter); the Tavern expedition wait wakes for Arena/Dungeons as before and now also leaves the wait (returns to the main loop) when anything else falls due. Scrapbook: after the 10 XP wins a search runs every Arena cooldown; after a fruitless search `NEXT_SCRAPBOOK` pauses 30 min (the loop then sleeps up to 30 min on purpose). Compiles, 73 tests pass; needs a release rebuild; not live yet.

- **Raids with 1–2 soldiers (2026-10-14, user):** `fortress::soldiers_for`, see `docs/fortress.md`; needs another release rebuild.

- **Release built 2026-10-14 (afternoon)** with everything from the backlog packages A+B, the Gem Mine rule and the fortress gold reserve; the bot is not started yet by Claude (the user starts it). After the start check: `[fortress] State:` line per character (TestChar1!), Fortress tab, `[check] Training … finishes at`, sacrifice/Barracks lines.

- **Gem Mine rule + fortress gold reserve (2026-10-14, user):** see `docs/fortress.md` "Gem Mine rule"; `[fortress] State:` line per login to diagnose TestChar1. Release built, the user starts the bot.
- **Backlog packages A+B done in code (2026-10-14, user; needs a release rebuild + live check):** Fortress plan (Academy rush after Fortress 6), no more skipped gathering during builds + XP overflow guard + loop wake-ups for the fortress, Hall of Knights during builds (not during the Fortress build), Barracks-aware soldier training, sacrifice of one soldier to force a new opponent, `SF_ATTACK_ONLY` mode for the main character (the user must add the account to `.env` `SF_ACCOUNTS` and set `SF_ATTACK_ONLY`), new Fortress tab, surplus-attribute floor 5× → 10×, secondary attributes are never bought for free choice (`attributes::best_attribute`). Details `docs/fortress.md` "Changes 2026-10-14". Still open from the backlog: gem mine rule, gold priority answer, unlock check (all in `docs/todo.md`).

- **Fresh state every pass (2026-10-14):** TestChar1 sat on a stale midnight view (finished City Guard shift, unclaimed calendar, a guild it had been kicked from) because nothing refreshed the state for a character skipping the Tavern; the only other `Update` (`fortress::military`) failed with "something went wrong". `play` now sends `Update` at the top of every pass and logs `[main] Update at the start of the pass failed: …`. Release built 2026-10-14 (includes all earlier pending items). Verify: TestChar1 claims calendar, finishes the shift, notices the missing guild; read the `[main] Update` line if it still fails (then the account-side Update error is real). Fortress otherwise runs fine on the other 11 characters (checked 13:00).
- **Event hunts yield to Arena XP wins (2026-10-12, user):** `hunt::wanted_hunts`, urgent when the event ends in < 24 h. Compiles; needs a release rebuild.
- **Beak to Tail mapped + reward order with resources (2026-10-12, user):** `src/missions.rs`; `tavern::choose_reward` ranks wood/stone above hourglasses while the storage has room. Tests pass; needs a release rebuild.
- **Ruffian event hunts (2026-10-12):** `WinFightsInHoF` + `WinFightsBackToBack` added to `hunt.rs`, see `docs/tasks.md`; the chest-3 beer is not used (user confirmed 2026-10-12: an extra paid beer slot, claim the chest at once, nothing to hold back – no code change needed). Release built, the user starts the bot.
- **Plenty of Men in the Sea mapped (2026-10-12, user):** rod 0, bait (worms) 3, merman 9, +5 / −5 (`src/missions.rs`, `FishingBait` ≠ dragon `Bait`). `cargo check` ok; needs a release rebuild. **Ruffian event (Gleeman, 4 days, Hall of Fame fight tasks, chest 3 = "buy another beer today") – design discussion open with the user**, nothing coded yet (questions: does the beer still cost a mushroom, task semantics, claim timing, mushroom-rule exception).

- **Ad automation removed (2026-10-11, user agreed):** `src/adtest.rs` deleted, no `AdvertisementsCompleted`/`PlayerNewWares` in `safe.rs`, no shop ad refresh, no lucky coin ads. TestChar1's `trust_counter` stays drained until it recovers by itself / real views. The memory note `lucky-ads-week-updates` is obsolete. Release built, the user starts the bot.

- **trust_counter refills (2026-10-11):** the main character showed 4, 3, then 4 again → a refilling credit, probably restored by verified (real) views; TestChar1 (simulated only) never refilled. Need: the time gap 3 → 4 and a real view on TestChar1 (see `docs/shops.md`).
- **trust_counter: theory corrected (2026-10-11):** the main character's counter went 4 → 3 on a later real ad, so it falls on real views too (see `docs/shops.md`); open: why real views were never refused. Older text follows.
- **trust_counter theory (2026-10-11):** the user's main character shows `trust_counter:4` after dozens of real ads, TestChar1 (simulated) counted 4→0 and is refused for 15+ h → it is a verification credit, not a daily quota (details in `docs/shops.md`). Next: a real view on TestChar1 to see if it restores; no more simulated ads meanwhile.

- **No quest/travel beer unless the chest pays mushrooms (2026-10-11, user; first gold-only, widened to XP):** `tasks::pays_mushrooms`; Chlamydie/Pagan therefore stay short of chest 3 today (gold). Tests pass; needs a release rebuild.
- **Quest beer (2026-10-11, user):** `tasks::quest_beer_needed` – ONE mushroom/day (shared with the travel beer) for a `DrinkBeer 0/1` task from 22:00 when it guarantees the highest unopened chest. Tests pass; needs a release rebuild; not verified live (Chlamydie and Pagan are 1 point short of chest 3 today).
- **Guild upgrades without a task keep only 1× reserve (2026-10-11, user)**, was 5×; surplus attributes still keep 5×. Release built, the user starts the bot.
- **Coupons with a level requirement (2026-10-11, user):** `roster/coupons.txt` accepts `CODE min_level=N`; six new level-50 codes added (25 mushrooms + 125 lucky coins each), every character tries them once it reaches level 50. Untested end to end (the Claim step for these rewards is the same as before). Tests pass; needs a release rebuild.
- **Dungeon progress shown as the current enemy (2026-10-11, user):** the character card (app + dashboard) shows `done+1`/10 (1/10 right after opening a dungeon, 10/10 at the boss) instead of enemies defeated; the "Dungeon enemies defeated" history metric is unchanged. Release built, the user starts the bot.
- **Guild switching reworked (2026-10-11, user):** `src/guild.rs`: no 3-day minimum, switch when Instructor AND Treasure are both ≥ +10, ranking 3×Instructor + 2×Treasure, check every 6 h with paged list (`GroupJoinList:0..4`, unverified paging), descriptions with "N/M" requirements we miss are skipped, stays while a guild-fight task (`GuildReadyFight`/hydra/portal) is open and leaves right after. Tests pass; needs a release rebuild. Watch `[guild]` lines.
- **Fortress: save for Fortress 4 + Barracks (2026-10-11, user):** `PLAN` now goes Fortress 3 → Woodcutter 3 → Quarry 3 → **Fortress 4 → Barracks 1** → Gem Mine 1 → Treasury 2 → Laborers' Quarters 3. After Quarry 3 the bot builds no Treasury / Gem Mine / Laborers' Quarters and does not fill a short wait with them – it saves for Fortress 4 so the very cheap, fast Barracks (many more resources) come ASAP. Barracks whitelisted in `safe.rs` + `fortress::build_ok` (only the plan builds it, level 1). Tests pass; needs a release rebuild.
- **Fortress plan extended + "Updating… 1 character left" stuck fix (2026-10-11, user):** `PLAN` continues after Laborers' Quarters 2 with Fortress 3, Woodcutter 3, Quarry 3, Gem Mine 1, Treasury 2, Laborers' Quarters 3 (the user said "gem mine lvl 1" twice, taken as a typo). Stuck indicator: a character waiting inside `tavern::run` (expedition `Waiting` sleep, up to ~30+ min) did not react to "Run end of day now"; the sleep now selects on `ctx::EOD_WAKE` and returns, and the main loop does not go to sleep while `ctx::end_of_day_waiting()`. Cause is a theory (Novotné was last seen at 21:00:33 and never reached the tournament step); verify on the next click. Tests pass; needs a release rebuild.
- **Fortress generic rules (2026-10-11, user):** `PLAN` is now Fortress 2, Quarry 2, Woodcutter 2, Treasury 1, Laborers' Quarters 2; after it `pick_generic` continues alone (income → Treasury [also when the next level exceeds the storage] → Laborers' Quarters → Gem Mine 1 at Fortress 3 → next Fortress level). `fortress::build_ok` + a check in `safe.rs` (Gem Mine only to level 1 below character level 125). Tests pass; needs a release rebuild. Open: Hall of Knights (needs a capture), units, counter-attacks; the user keeps telling his own build order, the bot follows it.

- **Fortress plan reordered (2026-10-11, user):** Fortress 2, Quarry 2, Woodcutter's Hut 2, Laborers' Quarters 2, Treasury 1 (income before time savers). Tests pass; needs a release rebuild.

- **Reserve rules (2026-10-11, user):** guild upgrades without a task keep 5× the shop reserve afterwards; the fortress ignores the reserve entirely (`fortress::run` uses all the gold, after the day's shop pass). Compiles; needs a release rebuild.
- **Guild upgrades without a task (2026-10-11, user):** `tasks::upgrade_guild_surplus` (gold-only Treasure/Instructor, ladder 5/10/25/100/250 gold then mushrooms = stop) runs before the surplus attribute buying; gold priority shops > fortress > spinning > guild > stats. Compiles; needs a release rebuild (log line `[guild] Upgrading …`).

- **Fortress build plan (2026-10-11, user):** `PLAN` list in `src/fortress.rs`: Fortress 2, Laborers' Quarters 2, Woodcutter's Hut 2, Quarry 2, Treasury 1 (waiting for resources, no skipping), then stop until the user dictates more; Treasury whitelisted in `safe.rs`. Tests pass; needs a release rebuild.

- **Fortress: Quarry added (2026-10-11, user built it by hand):** build order Fortress → Woodcutter's Hut 1 → Quarry 1 → Fortress/Laborers' Quarters together; gathering also when the collectable amount covers what the next build misses (starting stock 17 wood / 13 stone). Quarry whitelisted in `safe.rs`. Tests pass; needs a release rebuild.

- **Fortress follow-ups (2026-10-11, user):** (1) tell the user if TestChar1 reaches level 25 and the Fortress does not unlock by itself (memory `fortress-testchar1-unlock`); (2) price table + internet tips recorded in `docs/fortress.md` (tips NOT adopted yet – ask: Quarry/Woodcutter to 3–4, Barracks 3–4, Hall of Knights 6, 1 soldier + counter-attacks, fortress buddy among our characters).

- **Fortress v1 written (2026-10-11, user: level 25 unlocked it):** `src/fortress.rs` (finish builds with 0 mushrooms, gather Wood/Stone/Experience, build Fortress → Woodcutter's Hut 1 → Fortress + Laborers' Quarters together, gold above the shop reserve after the day's shop pass), whitelisted in `safe.rs` for exactly these three buildings. Rules/captures in `docs/fortress.md`. Compiles + 2 unit tests; NOT run live – needs a release rebuild; TestChar1 reaches level 25 first. Watch: `[fortress]` log lines, mushrooms unchanged, whether `FortressBuildFinish` is accepted, whether other characters need an `UnlockFeature` for the Fortress at level 25 (unknown ident). Open: the Quarry/other buildings (user answers later).

- **Revealing Lady mapped (2026-10-11, user):** socks 0, cloth pile 0, couple +12, task bonus +5, failure −5 (`src/missions.rs`, `docs/expeditions.md`); the 2026-10-07 runs fit exactly (12 + 10 poster + 5 = 27; 12 − 5 = +7). Release built, the user starts the bot.
- **OPEN question (2026-10-11, user: "max chest every day"):** Chlamydie (12 p, TravelTo 1/2) and Pagan (12 p, TravelTo 0/2) both have `DrinkBeer 0/1 (2 p)` open: ONE beer (1 mushroom) alone gives chest 3. The current rule forbids it because the chest has no mushrooms (`chest_worth`). Proposed: extend the 22:00 last-minute one-beer rule to "a 1-beer DrinkBeer task completes the last chest" (and a beer drunk for the travel rule counts for it too). Waiting for the user's yes.

- **AD LIMIT FOUND (2026-10-11):** TestChar1's `trust_counter` counts ads LEFT (4,3,2,1,0 over the day's five ads), the sixth got `advertisement limit reached`; the limit was still active at 02:11–02:17 the next morning (reset time unknown – check when the first ad of a day succeeds). Plan 2 shop + 3 lucky = 5 uses it up exactly. Details in `docs/shops.md`. Lucky-ad week observation continues (update the user).
- **Gleeman day summary + open Sanek question (2026-10-11, user asked how the last day ended):** nothing had recorded the final chest/task state (progress.log keeps 100 messages; attribute buying flooded it), so it could not be answered. `roster::snapshot` now stores `gleeman` {daily/event: points earned, every chest need/opened, tasks still open} in `days/<date>.json` (written by the 23:50 report). Open: Sanek's 2026-10-10 issues show `[hunt] Backpack full, cannot take off the Shield (12×)` at 23:51 even after the 16:32 build (bare hands for an Assassin = Weapon + Shield = 2 slots; the free-slot pre-check passed but the second take-off found none?) – the message now prints backpack size/free/stripped; check it next time. Release built, the user starts the bot.

- **Ad gap (2026-10-10, user):** every ad claim on TestChar1 (shop refresh or lucky coin) waits for ≥ 5 min (+ ≤ 60 s jitter) since the previous one (`adtest::wait_ad_gap`, `roster/TestChar1/last_ad.txt`). Compiles; needs the release rebuild. See `docs/shops.md`.

- **Sanek stuck on the Gleeman fight tasks (2026-10-10, user "wtf"):** Assassin → bare hands takes off Weapon + Shield = 2 backpack slots, he had 1 free ([hunt] skipping since at least 12:26), so `WinFightsBareHands` (2 p) and `WinFightsNoEpicsLegendaries` 3/5 (4 p) never ran: 4 of 5 points, chest 1 not even open; `TravelTo(MoldyForest)` 0/2 needs Thirst for Adventure (0, City Guard until 21:55). Root cause found with the user: Sanek wears ONE epic and has ONE free slot, so the NoEpics hunt (needs 1 slot) was possible, but `wanted_hunt` picked only the FIRST open fight task (bare hands) and gave up when it did not fit. Fix: `hunt::wanted_hunts` returns all open fight hunts, `hunt::ensure_room` frees slots with `potions::make_room` (drink a better/stacking potion or sell the least important, user 2026-10-10) and a hunt that still does not fit is skipped in favour of the next one; the skip message lists what the backpack holds. Compiles, not live – needs a release rebuild (the 16:15 build does not have it).

- **Daily lucky coin ads on TestChar1 (2026-10-10, user; window 00:05–23:55):** 3 per day, randomly spread (`adtest::daily_lucky`, plan `roster/TestChar1/lucky_ads.json`), log `roster/TestChar1/logs/lucky_ads.csv` with the `trust_counter` per claim. OBSERVE ~1 week (until about 2026-10-17): read the csv, check trust_counter trend + account behaviour, then ask the user about more. **The user wants to be UPDATED on this during any implementation work in the following week (until about 2026-10-17): at the start of each task/turn mention the lucky-ad observation (read `lucky_ads.csv`, trust_counter, anything odd), so neither of us forgets it.** Compiles; needs a release rebuild + restart. Details: `docs/shops.md`.

- **Lucky-coin ad experiment RAN (2026-10-10 14:51, TestChar1):** server accepted `AdvertisementsCompleted:1` (raw response said lucky coins 163), but the following `Update` and `now.json` still showed 160 – user CONFIRMED +3 credited (163 lucky coins) and the TV is still shown; the bot's `Update` did not show the coins (stale). Open: can the TV be claimed repeatedly / how often? The user measured it on their own account: 33 ads in a row, all gave 3 lucky coins, a new TV ~1 min after each, no limit seen. Decision pending: automate or not, daily cap, what to spend the coins on (see `docs/shops.md`).
- **Lucky-coin ad experiment written (2026-10-10, user):** `roster/TestChar1/ad_test` = `lucky` sends `AdvertisementsCompleted:1` (user's capture of the flying TV, 3 lucky coins) after a simulated 11–16 s watch and logs lucky coins before/after + the raw response to `ad_test.log`; whitelisted only in that mode (`adtest::custom_allowed`). Not run – needs a release rebuild; user creates the flag file while a TV is visible in the game. See `docs/shops.md`.

- **Travel beer (2026-10-10, user):** new mushroom exception in CLAUDE.md (3): one beer when the last Gleeman chest lacks one `TravelTo` visit, no ALU, and an offered expedition passes that location (Mrožik missed a 125 g chest that way). `tasks::travel_beer_needed` + unit test; once per day; a beer gives 20 min ALU (`BEER_ALU_SEC`, confirmed by the user); only from 22:00, once per day (marker `roster/<char>/travel_beer.txt`). Not live yet – needs a release rebuild; first real use: check that the beer's ALU really covers the expedition and that the visit counted.

- **Late spin round (2026-10-10, user agreed):** TestChar1 had 59 g when the daily shop pass ran (reserve 52.36 g → "Not spinning"), then the Gleeman chest etc. brought it to 252 g, but shopping runs once a day so the 43.6 g Magic Shop item was never spun. New `shops::respin`: after the day's pass is done, whenever gold ≥ cheapest non-epic spin item + reserve, a spin-only round runs (no upgrades/potions/tasks/attributes/ad refresh; log `[shops] Gold … is above the reserve … again, spinning once more` and the usual `Spun Nx` summary); a failed buy (full backpack) blocks further rounds that day. Compiles, not live – needs a release rebuild. Details: `docs/shops.md`.

- **"Why up?" box slimmed down (2026-10-10, user; bought attributes dropped too, per user):** `roster::changes` no longer lists level-ups, ordinary new items or ordinary potions. It now shows: a new epic/legendary (slot only, no stats, WITH the item icon), a clearly better weapon (average damage before → after, ≥ +15 %), a huge upgrade of any other slot (value ≥ +50 %), the best potion setup (main attribute + CON + Eternal Life, all 25 %) when it was just reached, and a new guild. Entries are now JSON values (string or `{t, icon}`), rendered in `dashboard.html`; the thresholds (`BETTER_WEAPON`, `BIG_UPGRADE`) are my picks – tell me if they should differ. Tests pass; needs a release rebuild. Pjotr's "+15 to every attribute" (2026-10-10) IS our own buying, correcting my first guess: `attributes::best_attribute` maximises weight/price and price depends only on how often an attribute was bought (Pjotr's counters: INT 89 ≈ 1.1 g/point, CON 71 ≈ 0.7 g, LCK 47 ≈ 0.35 g, STR/DEX 14 ≈ 0.09 g), so the side attributes (weight 10 %) at ~0.09 g have almost the same ratio as INT (100 %) at ~1.1 g and get bought alongside it; the extra INT +10 is the Gleeman task. Working as designed; if the user thinks side attributes are not worth gold, lower their weight or add a minimum ratio.

- **Epic sprite mismatch explained (2026-10-10, user):** the class-specific epics that do not match the card previews are most likely Halloween-event epics – an event is running and only Halloween epics are dropping, whose sprites are not in the regular epic sprite range (50–68 per class variant) that `item_icon` assumes. So the "wrong sprite for epic items" point below is probably not a mapping bug but different event sprite ids; still to confirm from `raw_model` / `item_class` in `roster/<character>/now.json` after the next release build. Stats are correct, only the icon is off.

- **Hunt priority + bottom search (2026-10-10, user):** Gleeman fight tasks now run BEFORE the Arena XP fights (no 21:00/10-wins gate) and the Hall of Fame opponent is searched from the very bottom upwards (6 pages). Not verified live; same release rebuild as the TestChar1 ad refresh. Side effect to watch: XP wins now wait while a fight task is open (each hunt fight uses an Arena cooldown).

- **Hunt: `WinFightsNoEpicsLegendaries` implemented (2026-10-10, user)** – `hunt::Hunt::NoEpics` strips all epics (needs enough free backpack slots), fights a weaker Hall of Fame player, re-equips. Not verified live; needs the same release rebuild as the TestChar1 ad refresh. Check TestChar1 `[hunt]` log lines afterwards (Taking off / Win / Putting back on).

- **Ad refresh now runs DAILY on TestChar1 only (2026-10-10, user)** – `adtest::daily_refresh` from the shop pass (Weapon, then Magic; marker `roster/TestChar1/ad_refresh.json`; today already used). Needs a release rebuild + restart to take effect; first automatic run 2026-10-11. OBSERVE TestChar1 for a few days: server warnings/errors, odd account behaviour, `trust_counter` (see `ad_test.log`); never more than 1 ad per shop per day. Only afterwards decide on other characters (ask the user).


- **Ad-refresh experiment (2026-10-10, user): WORKED for BOTH shops on TestChar1** (free, mushrooms 37→37, new offers; `trust_counter` 4 for Weapon / 3 for Magic; `skipvideo:1` at login even after use → not a reliable flag). Details + open points in `docs/shops.md`. Second-use test CANCELLED by the user (max 1 ad per shop per day, never probe more); automation is the user's call, not decided. Code `src/adtest.rs` stays flag-gated, TestChar1 only.

- **WATCH (next session, user will /clear): Wecros's shop purchase 2026-10-10.** The user saw these gold-priced offers in Wecros's Weapon Shop at ~00:58 (screenshots `my_input/helm.png`, `image.png`, `necklace.png`, `necklace 2.png`): Molly's Hatchet (weapon 10–26, LCK +12, 6.68 g; he wears a 3–9 club), Gem Amulet (CON 17, LCK 15, 43.60 g), Gangster's Necklace (CON 23, 17.70 g), Thorn Helm (armor 146, CON 18, 14.01 g; worn Steel Bucket armor 133, CON 17). By our formula all four are upgrades and he had ~209 g; the shop pass only runs once a day after the Tavern is done (user likes that, 2026-10-10), so it had not run yet at 01:05. **Expected:** Hatchet first (biggest gain), then the Gem Amulet (NOT also the Necklace – one amulet slot, after equipping the Gem the Necklace is no longer an upgrade), then the helm. **Check:** `roster/Wecros/logs/inventory.log` (`[shops] offer …` lines + `equipping …`) and `[shops] Buying an upgrade` in the log. If the Hatchet was NOT bought although offered and affordable → bug in the shop step (`shops::best_upgrade`); if the offers were already the same the evening before → the bot missed them yesterday. Related open points: armor is ignored in item value (precedent "ignore armor"), buying big upgrades before the Tavern, price-aware choice between near-equal upgrades (Gem vs Necklace), simulation check of the weapon weights.

- **Weapon value: bare hands floor + item journal (2026-10-10, user: Wecros still wears a 3–9 weapon at level 16):** the game ignores a weapon whose min AND max are below the unarmed damage (`get_hand_damage`: 1–2 up to level 10, then `0.7 × (level − 9) × class weapon multiplier`, Assassin 0.875 / 1.25 off-hand; Berserker L16 = 7–13), so `inventory::weapon_value` now uses `effective_avg_damage` (max of weapon and hands). Only Wecros is affected today (all others are above their hands). **Open: why Wecros found no better weapon in 3 days** (his other 8 slots were upgraded; Berserker uses Warrior-class weapons only, `can_be_used_by`) – nothing recorded it and the progress log keeps only 100 messages. New uncapped `roster/<character>/logs/inventory.log`: every equip/sell decision with the item's class, price and stats (`inventory::journal`), plus every class-usable weapon the shops offer (price, value vs equipped, our gold) once per daily shop visit. After the next day read Wecros's `inventory.log`. Needs a release rebuild. Still open: an empirical simulation check of the weapon weights (user said fine).

- **Mimimimi11 missing from the win-rate charts (2026-10-10, user):** her in-game name is `MimiMimi11` but `.env`/`roster.md`/folder say `Mimimimi11`. `sf-api` `Lookup::lookup_name` is exact-case, so other characters could not load her in the duel rounds (`missing:["Mimimimi11"]` in `tournament/2026-10-09.json` and `-10.json`), and the older round files spell her `MimiMimi11`, which the dashboard (matches by the roster spelling) never joined. Fix: `roster::game_name(nick)` (`roster/<nick>/game_name.txt`, written by `write_now`, I wrote hers by hand) is used for `ViewPlayer` + `lookup_name` in `tournament::simulate`; `tournament::rounds()` maps player nicks case-insensitively to the roster spelling (heals old files). Needs a release rebuild; then "Run end of day now" re-runs today's round. **2026-10-09 (final) round stays without her** (it cannot be recomputed from live data). Chlamydie: she IS in the 2026-10-10 round and in the dashboard data (win rate 54.4 %); preview rounds are rewritten by every character that runs (last writer wins, lock removed), so an intermediate dashboard build may have shown her missing – not reproduced.

- **Win-rate matrix colours + outlier hints restored (2026-10-10, user: green/red cells and the dotted-underline explanations vanished):** the card-layout commit `9b7f0d9` (2026-10-09 16:35) dropped the CSS for the head-to-head table (`.mx`, `.w`/`.l`/`.self`, `.outlier`, plus `.tablecard`, `.h2`, `.dot`, `.empty`) while the JS kept setting those classes. Re-added to `src/dashboard.html`; needs a release rebuild (the page template is compiled in). Lesson: after a big CSS rewrite diff the removed rules against what the JS still uses.

- **OPEN: wrong sprite for epic items (2026-10-10, user: Květoš's Possessed Eyeball Gun shows as an axe, stats correct):** `item_icon` gave `1_62_1_3.png` (an axe in every class variant); the only other epic seen in the data (TestChar1 gloves) is also model 62, which looks suspicious (the pack has epic weapon sprites 50–68 per class variant 1/2/3 and 61–63 look shared). Normal items map correctly (class variant works, e.g. `1_5_3_3` = bow). Cause unknown; snapshots now carry `raw_model` (`full_model_id`) and `item_class` per equipped item (`roster.rs`), so after the next release build / restart read them from `roster/Květoš/now.json` and fix `item_icon` (probably the epic sprite id is not `model_id` or is derived from `full_model_id`). Needs a rebuild.

- **"strength" → "power" everywhere (2026-10-09, user: "strength" is the STR attribute, the formula result is Power):** `history.csv` column, `now.json`/dashboard JSON key, `arena::power`, `hunt::own_power`, `Snapshot.power`, HTML. `read_history` maps an old `strength` header to `power`, and every `write_day` rewrites the header, so old files migrate themselves (no data edit needed; old `now.json` shows NaN/dash for power until the character writes it again, ≤ 10 min after start). Needs a release rebuild. Unchanged: guild "strength" (members × avg level), `strength_ratio` highlight category slug.

- **Day 0 redefined: level 1, base stats + starting weapon (2026-10-09, user dictated the values):** all 11 characters' `roster/<nick>/days/2026-10-07.json` + the Day 0 row in `history.csv` (level 1, `strength` = Arena formula on base attrs, no items except the starting weapon; Assassin Sanek has two weapons, stored as Weapon + Shield slot) were rewritten by hand (local, gitignored). Pjotr INT was dictated as "188", taken as 18 (typo; same as the other demon mage). No shields yet (Paladin etc. have none; `Fighter` has no shield field anyway). `tournament::fighter_from_day0` now also builds the Assassin's second weapon. "Run end of day now" re-runs `run_day0` only when `roster/tournament/rerun-day0` exists (deleted after use); I created that marker, so the next click regenerates `tournament/2026-10-07.json`. Needs a release rebuild first. Other history rows (rank, honor, gold, hourglasses) of Day 0 were left as they were.

- **Potions: secondary-stat swap without a full backpack (2026-10-09, user request):** new `potions::swap_secondary` (called from `potions::run`) replaces a drunk non-target potion with a better target potion waiting in the backpack at once. Compiles (`cargo check`); not run live – needs a release rebuild, then look for `[potions] better target potion in the backpack: removing the active …` (Chlamydie: Dex/Str out, INT/Eternal Life in). Rule in `docs/potions.md`.

- **"Run end of day now" no longer re-runs Day 0 (2026-10-09, user: unnecessary now):** `main.rs` manual end-of-day = today's
  duel round + preview report only. `tournament::run_day0` still runs once on a character's first login (line ~458), so
  the older note below about the manual button re-running it is superseded. Release built, the user starts the bot.

- **Mushroom chart fixed + saved-fights text log (2026-10-09, user request):** (1) the Mushrooms chart is the cumulative
  total gained over the character's whole life (like gold/XP, it already was); `roster::write_day` now takes
  `max(notes ledger, balance growth since the previous history row)` as the day's `mushrooms_gained`, because the ledger
  missed ~10 on Sanek's day 1 (14 in the chart vs 28 balance like everyone else; cause not provable, that day's notes are
  gone; NOT the Gleeman chest 3 – it only gives gold). Sanek's 2026-10-08 row was corrected by hand to 23. (2) `roster/arena_highlights.txt`
  (local, gitignored): one line per saved fight `time | character | vs opponent | msg id | category: why; …`; written by
  `arena_highlights::update_log`; when a character beats a record the category disappears from the old line and the line
  is deleted when none is left. Side fix: an older fight is un-marked in the game only when it no longer holds ANY record
  (before, beating one category un-marked it even if it still held others). Needs a release build.
- **Shop reserve bug fixed (2026-10-09, user: "100 % saw something for gold, the reserve doesn't work"):** the reserve was in-memory only; after the 18:44 restart the shops were already spun empty so every character ran with reserve 0 and the surplus attribute buying (floor 5 × reserve) spent nearly all gold (Květoš 7.5 g, Filminy ~25 g, Mimimimi11 ~27 g, PajaRizz ~46 g). Now persisted in `roster/<character>/shop_reserve.json`, a new day starts from yesterday's value, fallback = gold price of the class's mushroom items. Compiles, not live yet (needs a release build). Details: `docs/shops.md`.
- **Potion importance = real strength gain (2026-10-09, user: 10 % × main 100 = 25 % × Luck 40, ties should depend on what we have):** `potions::importance` now = size × attribute without potions (base + equipment) × arena weight (100/80/40/10); Luck stops counting at the crit cap (Luck ≥ 20 × level) and `targets` then uses the bigger secondary attribute instead of Luck. Replaces the old rank + size scale (and the `>= 1.0` "useful" threshold is now `> 0`). Compiles; not live yet. Pet bonus ignored, Eternal Life fixed on top. Needs a release build; watch `[potions]` lines (what is bought, swapped, sold).
- **Potion trimming prefers swapping over selling a useful potion (2026-10-09, user):** `potions::room_step` step 2: the least important bag potion is drunk if it stacks; if it is main/CON/Luck and a less important removable active potion exists (and no active of its type), that active one is removed and this one drunk instead of sold; secondary-attribute/redundant ones are still sold. `importance` now ranks Luck ≥ 1 even when Eternal Life takes the third target slot. Compiles; not live yet (needs a release build).
- **Shop spinning with potions at a full stock (2026-10-09, user: Pagan (STR) skipped cheap small DEX potions in the Magic Shop):** `shops::spin_offers` only counted potions while the potion stock was < 4, so with 4 potions in the backpack the cheap gold potions were never used to spin. Now potions are always spin offers and the spin loop calls `potions::trim_stock` after each purchase (least important potion drunk/sold, stock stays at 4). Compiles; not live yet – check `[shops] Spun …` totals/costs and that the stock stays at 4. Needs a release build.
- **Release run 2026-10-09 18:44 – coupons, dungeon + scrapbook unlocks verified live:** `[coupons] Redeemed …` then `Claimed the reward …` on TestChar1, Filminy, Mrožik, Wecros, Květoš (+ more); Mimimimi11/PajaRizz `rejected:error` (already redeemed by hand). `Unlocking feature (30/1)` and `(5/1)` worked, first Desecrated Catacombs fights won (+1287 xp). Since then added (not built yet): accept pending ident 9 (beginners task list, user request) in `ACCEPTED_UNLOCK_IDENTS` + `safe.rs`; needs a release build (exit the bot first) and a log check for `Unlocking feature (9/1)`. `40/1` still unknown.
- **Coupon automation written (2026-10-09, user chose full automation; code `N3UTR4L-EU31` in local `roster/coupons.txt`):** new `src/coupons.rs` (called from `daily::run`): POST `https://coupon.playa-games.com/redeem` (form `coupon`, `paymentstring`, `lang`), then `ClaimablePreview` + `ClaimableClaim` of the Coupon mail; `paymentstring` = `<player id>_<ownplayersavecharacter[0]>_<[len-2]>_1` (two captured samples agree, `SimpleSession::char_save()` keeps the raw numbers; new direct dependency `reqwest`). `safe.rs` allows view/claim only for a Coupon-type mail from our own Mail. Tests for the string pass; NOT run live yet – needs a release build, then check the log for `[coupons] Redeemed …` / `Claimed the reward …` and that the status text for already-redeemed characters is sane. Details: `docs/coupons.md`. Note: the user's Pagan capture suggests City Guard was unlocked by the same `30/1` list; I still treat ident 30 as the dungeons/first-visit unlock (unlock list at login `30/1,9/1,5/1,40/1`).
- **Dungeon unlock implemented (2026-10-09, user captured the game client on Novotné and Mimimimi11):** at login the server lists pending unlocks (`unlockfeature:30/1/9/1/5/1/40/1`); the client sends `UnlockFeature` `30/1` (params base64 `MzAvMQ==`) when the Dungeons tab is opened, after which Desecrated Catacombs go from `-1` to `0` (open). The bot never did this, so most level-16 characters only had a finished Training Camp (only Chlamydie, Sanek, TestChar1 had been unlocked in the browser). `dungeons::run` now sends `UnlockFeature` for pending main ident 30 before choosing a fight, then refreshes with `UpdateDungeons`; whitelisted in `safe.rs` only for `main_ident: 30`. Ident 5/1 is very likely the Scrapbook (user saw `scrapbook.r` arrive when it disappeared; request not captured) – the user wants it on every character (2026-10-09), so the bot now accepts idents 30 and 5 (`ACCEPTED_UNLOCK_IDENTS`, whitelisted in `safe.rs`); check the log for `Unlocking feature (5/1)` and that the card shows a Collection value. Idents 9/1, 40/1 stay pending and unknown (the user does not know them either) – left alone; the `No open dungeon (pending unlocks: …)` log stays. Compiles; NOT seen live yet. Needs a release build + a look at the logs (expect `Unlocking a dungeon (30/1)`, then a Desecrated Catacombs fight). Details and later unlock conditions: `docs/dungeons.md`.
- **Card dungeons list = only dungeons in progress (2026-10-09, user request):** finished dungeons are no longer listed (open ones incl. 0/10 stay); none left → "No dungeon in progress". The "only Training Camp" the user saw was real data: most characters have just a finished Training Camp, the rest are still locked. dashboard.html + app.html. Needs a release build.
- **Card: empty second hand crossed out, tiles sorted by rank (2026-10-09, user request):** an empty Shield slot (nothing in the second hand, only when the loadout is known) gets a red cross (`.pdslot.nohand`, dashboard.html + app.html). Character tiles are ordered by Hall of Fame rank: Charts tab (`tiles()`) by the selected day's rank, the live Characters tab (`renderTiles()`) by the current rank; no rank = last. Needs a release build + visual check.
- **Druid fight decoded (2026-10-09, user pasted a fight vs a Druid):** bear form = stance 11, swoop = `type=13` + free regular attack. `arena_highlights` now has `swoops`, `swoop_streak` and `bear_crits` categories for our own Druid (thresholds ≥ 3, my guess, tell me if different). Unit test added. Details in `docs/arena-highlights.md`. Needs a release build.
- **Card HP/armor tables from the user (2026-10-09):** HP = CON × mod × (level+1), mod Mage/Bard 2; Barbarian/Plague Doctor/Assassin/Ranger/Demon Hunter 4; Druid/Battle Mage/Warrior 5; **Necromancer 6 (sf-api: 4, scaled ×3/2 in `roster::derived`)**, Paladin 6. Armor reduction = armor × mod / own level, capped: Barbarian 0.5/25, Ranger 1/25, Paladin 1/45, Mage 1/10, Plague Doctor 0.5/25, Necro 2/20, Demon Hunter 1/50, Bard 2/50, Druid 0.5/25, Assassin 1/25, Warrior 1/50, Battle Mage 5/50 (own table in `roster::derived`; sf-api differs for Plague Doctor, Druid). Needs a release build.
- **Card fallback for old days + short potion labels (2026-10-09, user request):** day snapshots without `derived` left the Luck/Con sub-lines blank and showed "DEFENSE" under the main stat. `legacyDerived()` in `src/dashboard.html` now rebuilds main stat, crit, HP (class multiplier × CON × (level+1), Eternal Life ×1.25, no portal/runes) and damage (weapon text `min–max dmg` × class factor × (1+main/10)) from the day's attrs/level/class; approximate, old days only. Potions show `STR 10%`-style labels under the icon (dashboard.html and app.html). Needs a release build + visual check.
- **Demon Hunter revive decoded (2026-10-09, user pasted a fight where the opponent revived 2×):** `type=14` row (see `docs/arena-highlights.md`). `arena_highlights` now counts revives by that type for both sides: `revives` (ours, ≥1) and new `opp_revives` (opponent revived ≥2× and we still won; threshold my pick, tell me if it should be different). Unit test added. Needs a release build.
- **Card shows the game's derived stats + potion icons (2026-10-09, user request):** `roster::derived()` computes damage
  (avg weapon hit × (1 + main attr/10), pre-armor, like the game's "~"), hit points (`UpgradeableFighter::hit_points`),
  crit % (LCK×5/(2×own level)), armor and damage reduction (sf-api formula); non-main STR/DEX/INT show "defense" =
  total/2 (matches the user's screenshot: 94→47, 99→49). Stored in `now.json` and in the daily snapshot (`days/<date>.json`
  → `derived`, `potion_items`), forwarded to the dashboard rows. Potion icons = `assets/items/12_<id>_1_1.png`
  (id = size 0/5/10 + STR 1, DEX 2, INT 3, CON 4, LCK 5; Eternal Life 16, inverse of sf-api's parse), without a countdown (user 2026-10-09: just the potions, no time; the name/size is the hover title; `left_sec`/`until_ts` still stored, unused). **Earlier days have no `derived`/`potion_items`** (shown as "–"/text) – only snapshots written after
  the next release build get them (the 23:50 report, or "Run end of day now"). Unverified against the game:
  unarmed damage. Card damage uses the **user's table (2026-10-09, from the game)**: weapon × factor × (1 + main/10), factor Berserker 1.25, Demon Hunter 1.25, Paladin 0.83, Mage 0.83, Necromancer 0.56, Bard 1.125, Druid 0.33, Scout/Battle Mage/Plague Doctor/Warrior 1.0; Assassin = (left + right hand avg) × 0.625 (`roster::derived`; deliberately NOT sf-api's `damage_multiplier`). Armor reduction **is** verified: capped per class (`max_armor_reduction`: Mage 10, Warrior/BattleMage/DemonHunter/Bard 50, Paladin 45, Scout/Assassin/Berserker/Druid 25, Necromancer/PlagueDoctor 20) – the user's Paladin screenshot's 45 % is that cap. Crit cap is 50 % for every class (Druid 75 % only while raging). Needs a release build + visual check.
- **Character card redesigned like the game's own screen + diacritic portraits fixed (2026-10-09, user request, reference `my_input/image.png`):**
  both cards (Characters tab `app.html`, Charts `dashboard.html`, shared `charPanel()` copied into each) now show a 4×4 grid:
  hat/chest/gloves/boots left, amulet/belt/ring/talisman right, portrait in the middle (name + [guild] overlaid, level bar
  below), weapon+shield between boots and talisman; then the 5 attributes in two columns (STR/CON/DEX/LCK/INT, total +
  base/bonus underneath), then potion chips. The Charts card feeds it the selected day's snapshot, the app card live data.
  Not done: the game's derived values (damage, hit points, defense, crit %, armor) and potion icons / countdown – not in
  our data. **Portrait bug:** `app::serve_asset` did not percent-decode the URL, so `Květoš`/`Novotné` (and any non-ASCII
  name) 404'd; now decoded (`percent_decode`, `..` rejected). All characters except TestChar1 have `portrait.png`.
  Needs a release build (bot was running → exe locked) and the user's visual check.
- **Charts tab opens on the latest day (2026-10-09, user request):** `src/dashboard.html` now defaults `upto` to the
  last date instead of Day 0 (`#day=N` in the URL still overrides). Also the Charts **tiles** (level, rank, power) now show the selected day's snapshot (`rows[date]`) and refresh on day change (tiles() runs from render()), not live `now`. UI label "Strength" renamed to "Power" everywhere (dashboard, app, leaderboard.md header); data keys unchanged. Pending: user confirms after next dashboard regen.
- **Arena fight highlights implemented (2026-10-09, new `src/arena_highlights.rs`, user request):** after a won
  Arena fight, measures a set of categories (crit/block/evade streaks, paladin block+heal, companion summon/crit,
  combo/rampage turns, mid-fight revive, winning at very low HP, a much stronger opponent, a single huge hit) and
  marks it via `PlayerCombatLogMark` (shows up in Quarter → Mail, like clicking "save" in-game) only when it
  beats that **character's own previous personal best** in at least one category – not an additive score above a
  fixed bar (first design, rejected by the user after seeing it: "nepotřebuju na každé postavě 10 záznamů").
  Thresholds are high on purpose and records are tracked **per character per category**
  (`roster/<character>/arena_highlights.json`), never compared across characters. The whole thing rests on a raw
  per-round combat-log format (`fight.r`) that sf-api does not parse at all for the server's current
  `fightversion` (silent `// TODO: Actually parse this` stub) – reverse-engineered field-by-field from 9 of the
  user's own real saved fights across 7 classes (necromancer ×2, plague doctor, berserker, bard, battle mage,
  assassin, paladin as our own side) over this session, each matched against the user's own blow-by-blow
  description of what happened. Full writeup, confirmed code table, category list and open questions:
  `docs/arena-highlights.md`. `PlayerCombatLogMark` is a `Command::Custom` sf-api doesn't know either (same
  base64-params mechanism as guild/daily), whitelisted in `safe.rs::custom_allowed` only for an id already
  present in our own `gs.mail.combat_log` – free UI action, no mushroom risk. `arena::run` now uses
  `safe::send_raw` (not `safe::send`) for the `Fight` command so both the parsed `GameState` and the raw response
  string are available. New unit tests (`arena_highlights::tests`) replay one of the captured fights verbatim as
  a parser regression test, plus a record-comparison test. `cargo check`/`clippy`/`cargo test` all pass (50 tests
  now, was 46). **Nothing verified live yet**: does `PlayerCombatLogMark` actually mark the fight (does the
  server accept it, does it actually show up in Quarter → Mail)? Is `gs.mail.combat_log` populated right after a
  `Fight` response, or does it need a separate fetch (`maybe_mark` degrades gracefully and just logs a miss if
  not – watch for "no matching combat log entry to mark yet" in the log)? Are the per-category thresholds
  reasonable, or do they mark too much/too little? Demon hunter revive and druid bear form/swoop were never
  confirmed against a real sample (no opponent of those classes found) – covered only by the generic signals
  (revive-from-≤0-life, crit streak), not verified to actually fire for them. Un-marking a beaten record (so only
  the single best fight per category actually stays saved in-game) is untested – see `docs/arena-highlights.md`'s
  open questions. **Needs a release rebuild** before any of this takes effect; user to report back once more
  class samples (or a live fight) are available to tune against.

- **Chart-day card now shows that day's own stats, not today's live ones (2026-10-09, user report):** the
  roster dashboard's charts tab already pinned *equipment* to the selected chart day's end-of-day snapshot, but
  the rest of the character card (Hall of Fame rank, Honor, Strength, Gold, Mushrooms, Lucky coins, the
  Attributes base/bonus/total table, Potions, Guild) still read live `now.json` regardless of which day was
  selected — so Day 0 showed today's current armor-bonus attributes, which makes no sense (Day 0 should be
  stat-wise bare). Fixed in two places:
  - `src/roster.rs`'s `snapshot()` (written to `days/<date>.json` every day) now also stores `attrs_total`
    (base + equipment/potion bonus per attribute, same shape as the live card's table) alongside the existing
    basis-only `attrs` (kept bare for `tournament::fighter_from_day0`, which needs the unequipped Day 0 baseline
    — not touched). `write_dashboard` now also forwards `level`/`honor`/current `gold`/`mushrooms`/`lucky_coins`
    (from each day's `history.csv` row) and `attrs_total`/`potions`/`guild` (from each day's `days/<date>.json`)
    into the dashboard JSON's per-date `rows[date]`, next to the existing `equip`.
  - `src/dashboard.html`'s `openCard()` now reads all of the above from `c.rows[dayDate]` (the day picked by the
    chart's day stepper) instead of `c.now`. Only what has no daily history at all — achievements, collection,
    XP progress, the dungeon list, "updated" timestamp — still falls back to live `now.json`, and is now labelled
    "(now)" in the card so it's not mistaken for that day's value. The main dashboard's tiles (outside the charts
    tab) are intentionally unaffected — they still show live current stats, per the original design.
  - Old `days/<date>.json` files written before this change lack `attrs_total`, so the Attributes table shows
    "No snapshot for this day yet." for dates already recorded before the fix; every day from today's report
    onward will have it. `cargo build`/`cargo test` pass (46 passed, 2 ignored; `changes_between_snapshots` and
    `fighter_from_day0`'s underlying `attrs` format untouched). **Not yet visually confirmed in a browser** —
    ask the user to check the charts tab (Day 0 particularly) after the next dashboard regen.

- **Attribute-purchase weighting + surplus-gold buying (2026-10-09, new `src/attributes.rs`):** when a task lets
  the bot choose freely which attribute to buy (`UpgradeAnyAttribute`/`SpendGoldOnUpgrades`), it no longer always
  picks the main attribute – it picks whichever of the 5 attributes is currently the best weight-per-gold (weight
  = the Arena power formula's weights: main 100 %, CON 80 %, LCK 40 %, the other two side attributes 10 %
  each; divided by that attribute's next purchase price). Also new: `tasks::buy_surplus_attributes` spends gold
  on attributes even with **no open task**, but only once gold piles up past 5× the shop reserve (the user's
  reasoning: attribute cost is fixed regardless of character level/income, so there's no rush to buy them, but
  letting gold just pile up is wasteful too since spinning the shop burns some of it on the buy/sell spread).
  The tricky part: the price of an attribute's next gold-bought point depends only on how many times *that*
  attribute has ever been bought with gold (never its value or character level), and the server doesn't expose
  this lifetime counter – so it's tracked ourselves, persisted per character
  (`roster/<nick>/attribute_levels.json`), advanced after every purchase and self-corrected (`[check] MISMATCH`
  log line, searches ±50 levels) if the price actually paid doesn't match what was expected. Prices come from a
  lookup table (`attributes::COST_TABLE`, levels 1..=216, 1 gold = 100 silver) sourced from
  sf.kalais.net/english/attributes.html (user-provided link) – **truncated at 216** because the site's own table
  turns unreliable higher up (blank/`"?"` cells past that point); beyond it the price is extrapolated with the
  table's last step. Builds and unit-tests pass (`cargo test attributes`: price table non-decreasing,
  extrapolation sane). **Not yet verified live** – no character has bought enough attribute points yet to
  exercise the self-correction path or hit the 216-level truncation boundary; watch for `[check] MISMATCH`
  lines and `[tasks] Buying … from surplus gold` after the next release rebuild.

- **Potion swap rule fixed (2026-10-09, user correction):** removed the `REPLACE_WITHIN` (≤ 3 days left) gate from
  `src/potions.rs` (`removal_ok`, `shop_step`'s `Replace` branch) — swapping a smaller active potion for a bigger
  same-type one now triggers purely on backpack pressure (full backpack + strictly better available), not on how
  many days are left on the active one. The old gate was based on a wrong assumption; see `docs/precedents.md`
  2026-10-09 ("Potion swap: smaller active → bigger bought one") for the corrected reasoning (drinking a bigger
  potion really does discard the smaller active one's remaining days — confirmed by the user — but waiting for it
  to run low doesn't actually preserve more value since ongoing small-potion refills can delay the swap forever).
  Compiles clean (`cargo check`); not yet run live — next character pass through `shops.rs`/`potions.rs` will
  exercise it, watch `logs/progress.log` for `[potions]`/`[shops]` swap/replace lines.

- **Paperdoll: real slot positions, square portrait, day-pinned equipment (2026-10-08/09, user feedback round 2):**
  - Grid rearranged per the user's correction (weapon + shield belong at the very bottom, not flanking the
    portrait): now hat (top-center) → amulet/breastplate → belt/gloves → ring/boots → talisman (bottom-center,
    above weapon+shield) → weapon/shield (bottom row). `grid-template-areas` in both `src/app.html` and
    `src/dashboard.html` (kept identical). Not yet confirmed against the user's actual in-game screen – ask if
    still off after they look at it live.
  - `.pdportrait` is now a fixed 130×130 box (`object-fit:cover`, was `contain`) so it's always a square
    regardless of the source image's own aspect ratio.
  - **Charts dashboard's card now pins equipment to the day being viewed**, not live `now.json` (the app tab's
    own card stays live – that distinction was explicit from the user). `src/roster.rs::write_dashboard` now
    reads each character's full `days/<date>.json` history (new `read_days` helper, `daily_changes` takes its
    output instead of re-reading the dir) and stores that day's `equip` (icons included) into
    `DATA.chars[i].rows[date].equip`. `src/dashboard.html::openCard` looks up `DATA.dates[upto-1]` (the globally
    selected chart day) and renders *that* snapshot's equipment, falling back to "No snapshot for this day yet"
    when absent.
  - **Known gap, not fixable retroactively:** every character's Day 0 snapshot (`days/<first-date>.json`) was
    written before the icon feature existed, so it has no `icon` field – only the text description. The paperdoll
    for Day 0 will show empty/icon-less slots; from tonight's real 23:50 report (Day 1) onward, new snapshots
    carry icons. Confirmed as expected with the user (2026-10-08), not something to backfill (the raw item fields
    needed for the icon were never saved for those old snapshots).

- **Dashboard's own card also got the paperdoll (2026-10-08, user-reported gap):** the paperdoll/hover-tooltip
  equipment layout only existed in the app tab's card (`src/app.html::openCard`) – the **Charts tab's own card**
  (`src/dashboard.html::openCard`, a separate implementation, opened by clicking a character tile inside the
  chart dashboard iframe) was still the old plain-text equipment list. Ported the same markup/CSS there (`c.nick`
  instead of `c.name` for the portrait path, otherwise identical). Both cards now read `now.json`'s `equip` map,
  which already carries `icon` (see below) – no new data plumbing needed, just the missing UI port.
  **Open question clarified with the user:** the card always shows the character's *current* (`now.json`,
  refreshed every ~10 min) equipment, not a per-day-in-the-chart snapshot – when day-0 (baseline) is still the
  only day on the chart, that's necessarily day-0's starting gear; once the first real day's report runs
  (~23:50, `write_day`) and day 1 appears on the chart (~1 h later incl. the 23:40 duel round), the live
  `now.json` will already reflect that day's end-of-day gear by then anyway, so no extra "pin equipment to the
  selected day" feature is needed – confirmed this matches what the user wants.
- **Character card: paperdoll layout (2026-10-08, user request):** the Equipment section in `openCard`
  (`src/app.html`) is no longer a text table – it's a CSS-grid "paperdoll" (`.paperdoll`) with the 10 item
  icons arranged around a central portrait the way the game's own character screen does (hat top-center,
  weapon/amulet/belt/ring left column, shield/breastplate/gloves/boots right column, talisman bottom-center),
  and item stats (`it.d`) only show in a tooltip on hover (`.pdslot .tip`, shown via `:hover`), not as always-
  visible text. Epic/legendary items get a colored border on the slot instead of colored text. The portrait
  image itself is `roster/<nick>/portrait.png` (see `roster/README.md`) – supplied by hand by the user, static
  for the challenge; a missing file just leaves the center empty (`<img>` `onerror` removes it), the bot never
  generates or touches it.
- **Character card: item icons added (2026-10-08, user request – end-of-day visual snapshots):** the Equipment
  table in the card (`openCard` in `src/app.html`) now shows the real game sprite next to each slot, not just
  text. `src/roster.rs::item_icon` builds the filename `{type}_{model}_{color}_{class}.png` from the equipped
  `Item`'s `typ.raw_id()`/`model_id`/`color`/`class` fields (`sf-api` already parses `color` with the same
  1-indexed convention the game's web client uses; `class` is 0-indexed `Class::Warrior/Mage/Scout` so +1 for
  the filename; raw type ≥ 10, i.e. talismans and beyond, always use variant/class 1 – matches `sf-tools`'
  `Loca.pic`, reverse-engineered from that independently open-source project). Added to the `equip` map built in
  `snapshot()` (shared by both the day-diff snapshot and `card_data`), so no extra server calls needed – it's
  the character's own already-fetched `GameState`. Icon pack vendored at `roster/assets/items/` (~1930 PNGs,
  43 MB, gitignored like the rest of `roster/` – never pushed to the public repo). `src/app.rs::serve_asset` now
  sends `.png` as `image/png` (was falling back to `application/octet-stream`). Not yet tested live in the app
  (needs a restart of the running bot to pick up the new build) – user to verify the icons actually render.
  **Portrait itself (the user's ask also included this): out of scope by design** – the user supplies it by hand
  since it won't change during the challenge; the bot only handles items. See `docs/precedents.md` 2026-10-08.
- **Character card: hourglasses added (2026-10-08, user request):** the card opened by clicking a character tile
  (`openCard` in `src/app.html`) now also shows "Hourglasses" next to Gold/Mushrooms/Lucky coins. Source:
  `gs.tavern.quicksand_glasses`, added to `card_data` in `src/roster.rs` (written to `now.json`, read by the app).

- **Fixed "invalid chest" spam at a new event theme's start (2026-10-09, user-reported: "všechny postavy by
  měly dostat uplně nové druhy questů"):** every running character hit this at the 2026-10-09 midnight reset,
  repeating ever since on every `tasks::run` pass. See `docs/tasks.md` for the root cause (event reward-chest
  reset arriving before the event task list syncs) and the fix in `src/tasks.rs::claim_chests`/`log_tasks`.
  **Needs a release rebuild + bot restart** – the bot was still running the old build when this was found, not
  restarted by Claude per the "user starts the bot themselves" rule.

- 2026-11-07: toilet fallback chain (epic -> gem -> plain item from 20:00), secondary gems held back for the toilet; NOT released/verified yet (docs/toilet.md).
## Where we are
- 2026-10-28: (1) **Expedition rewards need 2 free backpack slots** (server message "backpack full ... free up at least 2 backpack slots", seen on the main character at 14/15): `tavern::run` calls `potions::make_room_with(session, true)` at the Rewards stage when fewer than 2 slots are free (loose gem -> potion -> kept item -> NEW Blacksmith socket swap -> last-resort epic, in that order); nothing freeable = bell alert `expedition-backpack` and the Tavern pass ends. (2) **Socket swap** (`inventory::socket_swap`): a backpack epic WITHOUT a gem slot that, with the expected gem, beats the worn non-epic item gets `BlacksmithAction::SocketUpgrade` (whitelisted, only for a backpack epic without a slot; `...WithMushrooms` still forbidden), is worn, and the plain item is sold. Level 90+, floor 2000 Metal / 4000 splinters (the user's by-hand price, real price unknown), a server refusal stops it for the day. UNVERIFIED live (command, cost, whether the item keeps its bag position: logged as `[smith] Socket upgrade ... paid X Metal / Y splinters`). (3) Witch: a **shield counts as a weapon** when she wants weapons (`witch::slot_wanted`, test). Tests pass, NOT in a release yet. Not verifiable by statistics yet: whether drops rise from level 100 (no bot character is 100).
- 2026-10-20: guild join fix (docs/guild.md "Failed joins"): `no matching join slots` guilds are avoided 12 h, a refused attempt ends the round; Wecros was guildless 16 h because FF15 headed his list every round. Tests pass, NOT in a release yet. Retracted: my ALU pace estimate (15 min/h) was wrong, the user started the characters late; the question whether the 22:00 guildless override leaves enough time for the whole Thirst for Adventure is open.
- 2026-10-20 00:30: **Release built** with everything since 10-19 evening (witch phase 4, cauldron gold logging). Phase 5 (free belt beer) put into docs/todo.md.
- 2026-10-20: Witch verified live (enchant ident = list position, cauldron works); phase 4 (spin with the witch type) implemented, tests pass, NOT in a release yet. Phase 5 (free belt beer) waits for the belt enchant to unlock.
- 2026-10-19: **Witch phase 2 (cauldron instead of a shop sale in `inventory::manage`)** implemented, whitelisted in `safe.rs` for plain backpack items of the wanted type only. Tests pass, NOT in a release yet. Watch `[inventory] Dropped into the witch's cauldron` and whether `required_item` stays current during the day.
- 2026-10-19: **Witch phase 3 (enchanting) implemented** after shops (`witch::enchant`, `safe.rs` whitelist with price cap). Ident = position in the witchshop list (UNVERIFIED); every attempt is checked against the new equipment, halt for the day on a mismatch, details in `roster/<char>/logs/witch.log`. Tests pass, NOT in a release yet. Verify on TestChar1 (level 67): witch.log TRY/RESULT lines. Phase 2 (cauldron) and 4/5 still open.
- 2026-10-19: Witch facts from the user (docs/witch.md "Findings"): unlocks are server-wide, only the newest unlocked enchant not yet worn is offered, one at a time (armor before ring); price 1940 g on TestChar1. Phase 3 must enchant one item, re-read, repeat.
- 2026-10-19: **Witch phase 1 (read only) implemented** (`src/witch.rs`, docs/witch.md "Phase 1"): raw `witchshop` parsing + `roster/<char>/witch.json` + a `[witch]` log line. Tests pass, NOT in a release yet. Next: phase 2 cauldron, 3 enchanting, 4 sell routing, 5 free beer.
- 2026-10-19: the Monday event with no-epics/no-chest-plate/no-gear/bare-hands wins is called the "Part-Time Nudist" event (user); noted in docs/events.md, docs/tasks.md.
- 2026-10-19: `last_resort_epic` now sells an epic ONLY when the backpack is full and every slot is an epic (user). Tests pass, not in a release yet.
- 2026-10-19: hunts free backpack room only with loose gems and gentle potion steps; never wanted potions (Eternal/main/CON), never epics (`potions::make_room_for_hunt`, docs/tasks.md). Tests pass, NOT in a release yet. Open: NoEpics logging of free/needed slots in hunts.log not added; Květoš did NoEpics at 04:40 with 6 worn epics and now has only 3 free slots – how stays unexplained.
- 2026-10-19: Monday event (4 days, ends Thu 23.10 00:00; tasks NoChestplate, BareHands, NoEpics, NoGear, 4 points; found under the Goblin Gleeman, user confirmed). Chest 3 (beer + ~1.5–2.7k gold) is low priority per the user. At 15:47: opened by Květoš, Mimimimi11, Mrožik, Pjotr, Wecros (NoEpics 10/10); the other 7 stand at 2 points.
- 2026-10-19: Witch capture with the armor enchant verified (worn BreastPlate index 2 = 31 Mario's Beard, ring 91); worn-item enchants are readable via `Item.enchantment`. docs/witch.md. Witch is still not implemented.
- 2026-10-19: guild `SWITCH_MARGIN` 10 → 20 (user). Not in a release build yet. Proposed but not done: fresh ViewGuild member check before leaving + rejoin of the old guild on a failed join.
- 2026-10-19: **guild-only expeditions/Dungeons implemented** (user: +100 % Instructor XP is almost a permanent XP event; guildless = pause, after 22:00 expeditions run anyway, Dungeons stay paused). `guild::dungeons_allowed`/`expeditions_allowed`, gate in `main.rs` + `dungeons::run`. Tests pass, NOT in a release build yet. Open question: the bot leaves a guild BEFORE the new join is certain (TestChar1 05:02–05:28 tried 8 times), which now costs XP time too – maybe check free places first.
- 2026-10-19: **guild 7/7 implemented** (user: one-time Instructor + Treasure 6 → 7 for 1000 g + 4 mushrooms each, all characters; `guild::STEPS`, docs/guild.md). Tests pass, NOT in a release build yet – needs bot exit + release build + restart. Verify: `[guild] Buying … 6 → 7` lines, mushrooms drop by exactly 4 per purchase, no watchdog alert, `guild_six.txt` gets `Instructor7`/`Treasure7`.
- 2026-10-19: **endless item swapping fixed** (`inventory::compare` symmetric, see docs/inventory.md "Endless swap fix"): Pagan (2 talismans) and Mimimimi11 (2 weapons) swapped items every ~10 s, every pass ended on the action limit and the Tavern stalled with full Thirst for Adventure. Tests pass; NOT in a release build yet – user must exit the bot, then a release build + restart. Verify afterwards: no repeating "equipping" lines for Pagan/Mimimimi11 in `logs/progress.log`.
- 2026-10-16: **expedition analysis** (no strategy change yet): `docs/expedition-analysis.md` + `scripts/expedition_stats.js` (Node, reads all journals: 1117 runs, 88.4 % reach 40). Screenshot of the encounter table matches our data. Findings: next chain step is offered only ~65–70 % of the time next round; pig → 1 option, drumstick → 2 next round; drumstick is ~1.1 points worse than a Dummy3 over two rounds; Gone With the Wind (+4/+2/+6, +10) verified from journals but not mapped. Candidate tactics A–F in the doc and in `docs/todo.md`; nothing implemented, waiting for the user to pick.
- 2026-10-16: **expedition strategy A+B implemented** (not yet in a release build): `tavern::restriction_cost` (drumstick −1.1, pig/drumstick extra −1.0/−0.5 mid-chain, 0 in the last round) + `rawid.rs` logs raw ids of unknown encounters into the journal `unmapped` ("raw id N") so seasonal missions (Gone With the Wind, LoveBirds) can be mapped. Also C+F: `chain_feasibility` (binomial, 0.65 per round) instead of the 0.7/0.35 constants for chain steps. Mission renamed Hot Carnal Craving → **Hot Carnival** (user). 81 tests pass. ⏳ After the next release build: rerun `node scripts/expedition_stats.js --since <build date>` and compare with the 88.4 % baseline; read the raw ids from `unmapped` and map Gone With the Wind (autumn). LoveBirds is Valentine (February, user 2026-10-16): cannot be seen/mapped before then, nothing to do now.
- 2026-10-16: **expedition choice by XP tier** (`tavern::choose_expedition`, `Mission::tier`): Gleeman location > tier (S: podium, dragon; A: pig, unicorn, Klaus; B: the rest) > shorter > ease. User: offers are 12.5/25 thirst for a long time, 2 short ≈ 1 long. Tests pass (78). ⏳ verify live after a release rebuild (not built yet; bot still runs the old rule). See `docs/expeditions.md` "Choosing an expedition".
- The bot is now a **desktop app** (`app.rs`: `tao` window + `wry`/WebView2, served over a custom `app://` protocol,
  not `file://` – see `docs/controls.md`), not just a tray icon. The "StFuGAME bot" shortcut opens a window with a
  **Characters** tab (a tile per character, on/off switch, current activity + live countdown, Thirst for Adventure
  bar) and a **Charts** tab (the dashboard). The tray icon still exists for global Start all/Stop all/Exit/Open log.
- **Every character defaults to switched off**, even on a brand new install – opening the app never starts anything
  by itself. Each character's on/off position is remembered in `roster/switches.json` (local only) across restarts.
  There is no `.env`-level autostart any more (`SF_AUTOSTART` was removed).
- **Several characters run in one process**, each in its own tokio task (`ctx::CHARACTER` task-local). State kept
  between calls uses `ctx::PerChar<T>` instead of a plain static. Accounts: `SF_USER`/`SF_PASS`/`SF_CHARACTER`
  (one, optional) + `SF_ACCOUNTS=login|pass|character;…` (more, for the friends' challenge) in `.env`. Logs:
  combined `logs/progress.log` (`[character]` prefix) + `logs/<character>/` (own progress.log, arena.jsonl,
  expeditions.jsonl).
- Character used for testing: **TestChar1** on **s31.sfgame.eu**, class **Battle Mage** (not Warrior – that was a
  wrong assumption from made-up demo data, corrected 2026-10-08 against the real `now.json`). Currently in guild
  **Venom**. Not running right now (all characters are off; the user starts them from the app when wanted).
- **5 friends' accounts** are in `.env` (`SF_ACCOUNTS`) but not yet started even once: Filminy (Scout), Mimimimi11
  (Paladin), Mrožik (Mage), Wecros (Berserker), Květoš (Demon Hunter). A 6th, PajaRizz (Bard), and a 7th, Chlamydie
  (Druid, owner not noted yet), are known but not yet added to `.env` – see `roster/roster.md`.
- All finished bot features: Tavern (expeditions), Arena, Dungeons, inventory, City Guard, daily rewards + Wheel of
  Fortune, Stable, shops (incl. spinning + potions bought there), potions, Goblin Gleeman + event tasks (incl. the
  costly-task planner: shell game/lucky-coin spins/beer), Hall of Fame hunt (class/bare-hands fight tasks), guild
  (auto-join the best + daily switch check with a 3-day minimum tenure), guild battle sign-ups.
- **Character challenge** (`roster/`, entirely local, gitignored): `roster/dashboard.html` is the one page to look
  at – character tiles + cards (current state) and charts (Gold/XP/dungeons/Arena wins total/Hall of Fame rank/
  mushrooms/strength/simulated win rate, day-by-day, "Why up?" panel explaining win-rate jumps). A daily simulated round-robin runs at
  23:40, the real daily report (history.csv, issues, dashboard refresh) at 23:50; "Run end of day now" in the app
  does both immediately as a preview (does not count as the real day). `roster/issues.txt` collects every
  character's biggest success + flagged issues for the day – only written at 23:50 or via that preview button, not
  continuously (the underlying per-character `notes.log` **is** written continuously, in case a manual read is
  needed sooner).
- **`progress.log` noise cleanup (2026-10-08):** the per-character log keeps only the last 100 lines
  (`report::MAX_LINES`), so verbose loops were pushing out the day's real events. Removed/collapsed (user request):
  Arena's per-opponent strength dump (keeps only "Challenging: X"), Dungeons' per-candidate dump, Hunt's per-inspected-
  candidate dump (logs only the chosen opponent), the "Nothing to do, next check in…" heartbeat in `main.rs`'s main
  loop, and the Shop's per-spin lines (up to `MAX_SPINS = 60`/day → now one "Spun Nx, total cost …" summary per run),
  plus the Shell game and Wheel-of-Fortune lucky-coin loops in `tasks.rs` (now one summary line instead of one per
  bet/spin), and `buy_attributes` (one line per purchase instead of two). Data for the dashboard/charts is read
  straight from `GameState`, never parsed from these log lines, so trimming them is safe.
- **"Day 0" baseline for new challenge characters (2026-10-08):** `roster::write_day0` fires once, right after a
  character's very first successful login (`main.rs::run_character`, before `play()`'s first action), as long as
  it has no `history.csv` yet AND is still level ≤ 3 (`DAY0_MAX_LEVEL`) – i.e. caught right after the tutorial,
  before dungeons/Tavern/Arena can level it up. It writes a `history.csv` row and a `days/<date>.json` snapshot
  backdated to "the day before the challenge's Day 1" (`roster::day0_date`, inferred the same way as
  `tournament::start_date`), so every character's chart starts at the same point no matter when it is actually
  added. `tournament::run_day0` then (re)runs a baseline duel round for that same backdated date, covering every
  roster participant loadable via `ViewPlayer` at that moment – re-run every time a new character reaches its own
  Day 0, so latecomers get folded in. A character that already leveled up before its first bot run (too late for
  an accurate baseline) is skipped with a log line, not silently given a wrong snapshot: **Chlamydie** hit this –
  she went from level 2 to 13+ within her first run (Training Camp farming) before any report was ever written, so
  no accurate pre-bot snapshot of her exists; only `notes.log`'s classified events survive (first login ~04:08,
  first dungeon win ~04:14, "Level up: 2 → 4" at 04:18), which only gives a rough lower bound, not real gold/rank/
  item data.
- **Chlamydie's Day 0 manually backfilled (2026-10-08, user request: "zasimuluj druid starting stats"):**
  `roster/Chlamydie/history.csv` and `roster/Chlamydie/days/2026-10-07.json` were written by hand (not from real
  data – there is none) with "level 2, fresh Druid, one tutorial run" numbers: level 2, base STR/DEX/INT/CON/LCK
  5/5/7/6/5 (strength 15, no equipment yet), no mushrooms/guild/potions. Gold 2.36, honor 101, rank 12560 are the
  user's own numbers (2026-10-08), not estimates. First tried borrowing 2 non-weapon items from TestChar1's
  current equipment for her "2 starting items", but the user rejected that (TestChar1's gear is from a much
  higher level, far too strong for a Day 0 baseline) – reverted to no equipment for now. **Decision (user
  2026-10-08): wait until 1–2 other challenge characters have their own real Day 0 captured, then borrow 2 of
  their actual fresh-level-2 items for Chlamydie instead.** Resolved the same day: **Novotné** (Plague Doctor)
  was the first to log in and get a real Day 0 (`roster/Novotné/days/2026-10-07.json` – level 2, rank 13474,
  honor 101, gold 2.36, 5 mushrooms, 102 hourglasses, equip Boots DEX+6 / Chest plate CON+2 / Weapon 2–6 dmg –
  confirms the mechanism works end to end). Borrowed the 2 non-weapon items (Boots DEX+6, Chest plate CON+2) for
  Chlamydie; final strength = 17.
  This fixes her Gold/XP/rank/strength line charts (picked up automatically by the next `write_now`, within
  ~10 min while she keeps running). It does **not** fix the duel/tournament baseline: `tournament::run_day0` can
  only simulate a battle from a character's *live* `ViewPlayer` data, so as soon as any other character joins a
  Day 0 round, Chlamydie would be pulled in with her real (already level 13+) stats, not these simulated level-2
  ones – unfair against others' genuinely fresh Day 0. Not solved; flagged for the user, since faking a full
  synthetic opponent (equipment etc.) for `simulate_battle` felt too fragile/invasive to do silently.
- **`SF_ACCOUNTS` / `SF_USER` optional 4th field / `SF_USER_ALT`:** an account can list a fallback login (e.g. the
  registration email) alongside the username; `main.rs::login` tries the primary login first and only retries with
  the fallback if that is rejected (user 2026-10-08: prefer the username, but some accounts need the email).
- **Day 0 mechanism confirmed working live (2026-10-08):** Novotné (Plague Doctor) was the first real challenge
  character started after the rebuild – `roster/Novotné/history.csv` and `days/2026-10-07.json` got written
  automatically and correctly (level 2, rank 13474, honor 101, gold 2.36, equip Boots DEX+6 / Chest plate CON+2 /
  Weapon 2–6 dmg). Chlamydie's manual Day 0 got its final touch-up: borrowed Novotné's 2 non-weapon items
  (Boots DEX+6, Chest plate CON+2) instead of TestChar1's (rejected – too strong for a Day 0 baseline); final
  strength = 17. Also wrote `roster/start.txt` = 2026-10-08 by hand, *before* any other character's first login,
  to lock the challenge's "Day 1" = today – without it, `tournament::start_date()` would have inferred "Day 1"
  from Chlamydie's already-backfilled 2026-10-07 row and computed every other character's Day 0 as 2026-10-06,
  one day off from Chlamydie's and Novotné's.
- **Arena opponent picking changed from the attribute formula to a simulated win chance (2026-10-08):** found
  digging into why TestChar1 was on a long losing streak (32 losses / 41 fights) despite always challenging "the
  weakest of 3" – the old `power()` formula is attribute-only, it ignores weapon damage, crit/block chance and
  class matchups entirely, so "weakest by the formula" isn't reliably "easiest in practice". `arena::run` now
  builds a `Fighter` for the character and for each of the 3 candidates (same sf-api types `tournament.rs` already
  uses for the daily duels: `PlayerFighterSquad`/`UpgradeableFighter`/`Fighter`/`simulate_battle`) and picks
  whichever candidate has the highest simulated win ratio (300 iterations, vs the tournament's 1000 – this runs
  every ~10 min per character, not once a day). The old formula (`arena::power`/`arena::total`) is kept as-is
  for `hunt.rs`'s Hall of Fame search (a full battle sim per scanned candidate there would mean far too many
  `ViewPlayer` calls). **Not yet verified live** – the user said to try it and revert if it doesn't actually
  improve the win rate (`docs/arena.md`'s Verification status table tracks this). **Needs a release rebuild
  before it takes effect** – the bot was running again (all characters) when this was written, so the rebuild is
  still pending; `cargo check`/`cargo test` both pass on dev, but the release exe does not have this yet.
- **Found and fixed a thundering-herd login bug + reduced CPU/IO load (2026-10-08).** The user toggled several
  challenge characters on one after another (not via "Start all", which already staggers logins –
  `control::start_all`) and 4 of them (Filminy, Květoš, Mimimimi11, Sanek) failed with `ConnectionError`
  ("Could not connect to the server") within the same ~5 min window; the PC also got noticeably slower. Fixes:
  - **`main.rs::throttle_login`**: a process-wide minimum gap (`LOGIN_SPACING_SEC` = 4 s) between ANY two login
    attempts across all characters, including reconnects after a session loss – not just the initial "Start all"
    stagger, which didn't cover starting characters one by one from their own tile switch (delay always 0 there)
    or several reconnecting together.
  - **Arena's `SIM_ITERATIONS` 300 → 100** (see the entry above) – 3 candidates × up to ~10 characters every
    ~10 min adds up; 100 is still plenty to rank 3 candidates.
  - **`roster::write_now`**: the dashboard rebuild (scans every character's folder – O(all characters)) now only
    actually runs once per 10-min window for the whole process, not once per character on its own independent
    timer (previously could fire close to once a minute with ~10 characters running).
  Not yet verified that this actually fixes the connection errors or the slowdown – needs a release rebuild and
  another multi-character start to confirm.
- **Actual root cause of the "ConnectionError" logins, found after a rebuild (2026-10-08): swapped credentials,
  not load.** The thundering-herd theory above turned out to be wrong for these specific failures – Filminy and
  Mimimimi11 kept failing even well after the throttle fix, spaced tens of seconds apart (clearly staggered).
  `sf-api`'s SSO client (`sso.rs::send_api_request`) maps ANY non-2xx HTTP status *and* any `"success": false`
  API response (wrong password, wrong/unknown login, account locked, real network failure – all of it) to the
  same generic `SFError::ConnectionError`, so "Could not connect to the server" is not trustworthy as "it's a
  network problem" – it just as easily means wrong credentials. Root cause here: **Filminy's and Mimimimi11's
  e-mails were swapped** in `SF_ACCOUNTS` (the user's own slip when typing them in, confirmed by the user).
  Fixed by swapping them back. Lesson: when several characters get `ConnectionError` on login and the bot itself
  hasn't changed, check the credentials before suspecting the bot/network.
- **Day 0 tournament round was not actually "everyone at level 2" (found and fixed 2026-10-08):** Sanek's first
  login triggered `run_day0` at 14:03, but by then Filminy/Mrožik/Wecros/Květoš/PajaRizz/Pjotr/MimiMimi11/Novotné
  had all been running since ~13:30 and were already level 4-7 – the round used live `ViewPlayer` data for
  everyone except the hand-fixed Chlamydie override, so most "Day 0" win rates (e.g. Květoš 0.4%, PajaRizz 88.9%)
  reflected whatever level each happened to be at 14:03, not level 2. Fixed properly (not just patched for
  Chlamydie): `tournament::run_day0` now builds a synthetic `Fighter` for EVERY participant from their own stored
  `roster/<nick>/days/<day0_date>.json` snapshot (`tournament::fighter_from_day0`, parsing level/base attrs/
  equipped items' "d" description strings back into numbers – `tournament::parse_item_desc`), falling back to
  live `ViewPlayer` only when a character has no Day 0 snapshot yet. This replaces and generalizes the earlier
  Chlamydie-only hardcoded fighter (removed) – her manually simulated baseline is just a snapshot like everyone
  else's now, no special-casing needed. `run()`'s regular daily rounds are untouched, still always live data.
  Needs `roster/<nick>/days/<date>.json` to exist (it does for everyone who has reached their own Day 0) and a
  release rebuild; re-run via "Run end of day now" in the app (also now re-runs `run_day0` – `main.rs`) once
  rebuilt, to regenerate `roster/tournament/2026-10-07.json` with the corrected data. Added `enum-map = "2.7.3"`
  as a direct dependency (matching sf-api's own pinned version) to construct `Fighter`'s attribute/resistance
  `EnumMap`s by hand; `Fighter`'s `ident` field needs `Default::default()` rather than naming `FighterIdent`
  directly – that type exists but its containing module isn't re-exported, so it can't be named outside sf-api.
  Rebuilt + re-run: win rates spread out sensibly (e.g. Květoš ~33% average, not near 0% against everyone) –
  except Chlamydie then showed **0% against everyone**, the opposite extreme: her synthetic baseline had 2
  non-weapon items but no weapon at all (per the user's original ask to avoid TestChar1's over-strong items),
  and `simulate_battle` makes a weaponless fighter deal essentially no damage. Fixed by giving her a plain Druid
  starting wand, **8–10 dmg** (the user's own number, not borrowed from anyone), added to
  `roster/Chlamydie/days/2026-10-07.json`'s equip – she now has the same 3 equipped slots (weapon + 2 armor) as a
  normal fresh character (e.g. Novotné: Boots/Chest plate/Weapon). Not yet re-confirmed after this last change –
  needs one more "Run end of day now" click. Dashboard also only auto-refreshes every 5 min
  (`<meta http-equiv="refresh" content="300">` in `dashboard.html`) – a browser tab opened right after a click
  can show stale numbers for a few minutes; hard-refresh (Ctrl+F5) to confirm.
- **"Run end of day now" progress indicator (2026-10-08, user: "chtělo by to nějaký ukazatel, že data se
  načítají"):** `request_end_of_day` now also stores how many characters were running at click time
  (`control::running_count`) into `ctx::EOD_PENDING`; each character decrements it (`ctx::eod_done_one`) once it
  finishes processing that request (report + Day 0/duels). The app's status tick (`app.rs`, ~2/s) now sends this
  count to `window.onStatus(status, eodPending)` alongside the usual per-character array; `app.html` disables the
  button and shows "Updating… (N characters left)" while pending > 0, then "Done – dashboard refreshed" for 15 s.
  Note this only covers characters that were running at the moment of the click – one started afterwards won't
  be counted (acceptable: it'll pick up the next click's request like before, nothing is lost, just not reflected
  in that particular progress count).
- **Head-to-head outlier annotations in the dashboard (2026-10-08):** investigated why Day 0 showed Květoš
  (Demon Hunter) losing 98% to Novotné (Plague Doctor) despite near-identical level-2 stats, but winning 92%
  against Mrožik (Mage) – confirmed via a throwaway test (built both fighters, swapped only their `class` field,
  the result flipped from 2% to 99.85%) that this is **real class-mechanic combat, not a bug**: Plague Doctor's
  poison tincture (stacking extra damage over 3 rounds, skipped vs a Mage, ignores a Paladin's block) and Demon
  Hunter's ~44%-declining revive chance (disabled vs a Mage) are both faithfully ported from the real game by
  sf-api's simulator. Per the user's request, this is now surfaced directly on specific match-ups rather than as
  a separate class glossary: `dashboard.html`'s head-to-head table flags a cell as an outlier
  (`h2hOutlierNote`/`.outlier` CSS) when its win rate is far (≥30 points) from that character's own average
  against everyone else, or is itself extreme (<8% / >92%), and shows a tooltip naming both classes' special
  mechanic (`CLASS_QUIRKS`) as the likely factor. Template lives in `src/dashboard.html` (`include_str!`'d into
  the binary by `roster.rs`), so **this needs a release rebuild** before it shows up in `roster/dashboard.html`.
- **Dashboard "Day N" labels now 0-indexed (2026-10-08, user request):** the baseline point (the backdated Day 0
  date) now displays as "Day 0", today as "Day 1", etc. – it previously displayed as "Day 1"/"Day 2" (purely
  positional 1-based labeling in `dashboard.html`'s JS, unrelated to the backend's own `day` numbering), which
  didn't match how we'd been talking about Day 0 vs Day 1 all along. Only the displayed text changed (x-axis
  ticks, stepper, tooltips, "Why up?" panel, head-to-head title, per-day table header) – the internal `upto`
  index and URL `#day=N` deep link are still 1-based, now one off from the label (acceptable, an internal/testing
  mechanism, not user-facing).
- **Shell game now runs independently of the chest-value planner and of `tavern_done` (2026-10-08, user:
  "goldy jsou postradatelnější než houby"):** unlike Wheel of Fortune (lucky coins) and beer (mushrooms), which
  stay gated by `plan`'s `chest_worth` check, `tasks::planned` now also adds `Extra::Gamble` whenever the
  `DefeatGambler` task is open and `Means::gamble` (≥ 5 g) is true, regardless of whether any unopened chest
  actually needs it. `tasks::run` also calls `gamble()` right after `claim_chests`, no longer inside the
  `tavern_done` branch – it can run any time during the day now, not just after the Tavern/shops are done (the
  other costly tasks, guild-skill and attribute buying stay exactly as before, gated behind `tavern_done`). New
  test `gambling_open_even_when_no_chest_needs_it`. `CLAUDE.md`, `docs/tasks.md` and `docs/precedents.md` updated.
- **Found and fixed a real starvation bug in `main.rs`'s main loop (2026-10-08):** the Tavern section does
  `if after != before { continue; }` to retry immediately whenever an expedition made progress – which is
  almost every single pass while one is actively running. Everything written AFTER that point in the loop body
  (shops, tasks/shell game, City Guard, **and** the tournament due-date/manual-request/daily-report block) was
  only ever reached on a pass where the Tavern state happened not to change – rare during a continuously
  progressing expedition, which can run for many minutes at a time. Found via the new "Run end of day now"
  progress indicator: it stayed on "N characters left" for 30+ minutes because characters mid-expedition never
  got back around to checking `ctx::take_end_of_day_request()`. This could in principle also have delayed the
  **real** 23:40 duels / 23:50 report for a character still deep in an expedition at that exact moment – not
  confirmed to have actually happened yet, but the mechanism was there. Fixed by moving the whole
  due-date/manual/report block to the very top of the loop (right after `write_now`), before the Tavern section,
  so it is now checked on every single pass regardless of what the Tavern does. Shops/tasks/City Guard are left
  as they were (lower priority than being deep in an expedition – not wrong just because those also get skipped
  on a `continue`'d pass; the main loop comes back to them very soon after, once the expedition finally pauses or
  finishes), but may be worth revisiting the same way later if anything similar turns up.
- **Second "N characters left" bug, same day:** after the starvation fix above, the progress indicator still got
  stuck (went 10 → 3 and stalled). Root cause: `ctx::eod_done_one()` was called at the *end* of the manual block,
  after `tournament::run`/`run_day0`/the report `Update` – but `take_end_of_day_request()` already marks the
  request "seen" for that character the moment it returns `true`, before any of that runs. If one of those calls
  hit `SessionLost` and the function returned early, the decrement never happened – and a reconnect wouldn't
  retrigger it either, since `manual` would now read `false` for this same request (already seen). Fixed by
  calling `ctx::eod_done_one()` immediately once `manual` is confirmed true, before doing any of the actual work,
  so exactly one decrement always happens per character per request regardless of what happens afterward.
- **Chlamydie's Day 0 baseline attributes were still way too low (found and fixed 2026-10-08):** even after
  adding the borrowed items and the Druid wand, her average Day 0 win rate stayed at ~1%. Built a throwaway
  `#[ignore]`d test (`fighter_from_day0` for her vs Novotné, printed both fighters) and found why: her *base*
  attributes (my original hand-picked guess from before any real Day 0 data existed – STR/DEX/INT/CON/LCK
  5/5/7/6/5) were roughly half of what real level-2 characters actually have. Now that several real ones exist,
  the pattern is obvious: Mrožik (Mage) and Pjotr (Necromancer) – both INT-main, like Druid – have the *exact
  same* base block, CON13/DEX9/INT18/LCK12/STR13, suggesting INT-main classes get a fixed stat split at creation
  regardless of race. Replaced Chlamydie's base attrs with that block (keeping her 2 borrowed items + the Druid
  wand on top); her simulated win rate vs Novotné went from 0% to 25% – still class-mechanic-skewed (Plague
  Doctor's poison, see the head-to-head outlier notes) but no longer absurd. Updated
  `roster/Chlamydie/days/2026-10-07.json` and her `history.csv` strength (17 → 38). Data-only change, no rebuild
  needed – re-run via "Run end of day now" to regenerate `roster/tournament/2026-10-07.json`.
- **Implemented the free Mushroom Dealer "welcome pack" (2026-10-08, `daily::claim_welcome_pack`):** the user
  captured the real request/response live via browser DevTools (Network tab) on one of the challenge characters –
  `ShopCatalog`/`ShopCheckout`, `Command::Custom` + base64 params exactly like the guild list, see
  `docs/daily-rewards.md` for the full capture and item details (`starterpacks_item_2`, price 0, gold/mushrooms/
  hourglasses/lucky coins). `ShopCheckout`'s response is a JSON blob *followed by* sf-api's normal `&key:value`
  tail – neither shape alone, so `GameState::update` can't be trusted on it. Added
  `SimpleSession::send_raw_only`/`safe::send_raw_only`, which skip updating the game state for these two commands
  entirely; the caller always does a normal `Command::Update` right after, which both refreshes the state and
  re-triggers the mushroom watchdog against the state from before the checkout. Safety invariant: only ever
  checks out an `identifier` whose catalog `price.amount` it just confirmed is exactly `0`, re-checked fresh every
  time, never hardcoded – the rest of this shop is the real-money one. Added a persistent marker file
  (`roster/<nick>/welcome_pack_claimed`, not `PerChar` state) once claimed – user 2026-10-08: unlike calendar/wheel
  (which have their own server-side daily reset timestamp to check against, no extra cost either way), the
  welcome pack has no natural "done" signal, so without this it would keep polling `ShopCatalog` every 30 min
  forever, even long after being claimed. Calendar/wheel need no such fix – `daily::run` only ever reads already-
  cached `GameState` fields to decide "is it ready", never an extra request, so checking every pass is free; the
  real claim command only ever fires once the server's own timestamp says so (next day). **Not yet verified
  live.** Release built, the user starts the bot.
- **Task/chest log now refreshes every 15 min instead of once a day (2026-10-08, `tasks::log_tasks`):** while
  watching for the welcome-pack's chest point math live, realized the human-readable overview was stuck at
  whatever it printed once per day – the underlying decisions (claim_chests, the costly-task planner) already run
  fresh every pass, only this printout was stale. `TASK_LOG_EVERY` = 15 min, `PerChar<Option<Instant>>` instead of
  a date guard; stops entirely once every daily and event chest shows `opened`, so it doesn't keep repeating a
  static view for the rest of the day. Live finding while building this: Mrožik and MimiMimi11 both reached
  10/10 arena wins (19:50, 20:14) with no beer attempt following – suspect the welcome pack's
  `ClaimNewCustomerPack` Gleeman task isn't actually crediting (the mushroom/gold reward itself landed fine), so
  the chest-3 point math (15 fixed + 2 arena + 2 beer = 19) falls 1 short of the needed 20 without it. Not yet
  confirmed with a fresh task printout – pending this fix reaching a running character.
- **Found and fixed a real bug in the costly-task planner: `natural_points()` wrongly assumed open dungeon tasks
  would finish on their own (2026-10-08).** Confirmed live: the welcome-pack suspicion was a red herring –
  `ClaimNewCustomerPack` DOES credit correctly, just with a delay (all 11 showed 1/1 after a restart gave it time
  to sync). The real blocker: 9 of 11 characters reached Arena 10/10 + the pack (18 points), chest 3 needs exactly
  20, and beer (+2) should have closed it – but `tasks::natural_points()` counted the OPEN
  `DefeatMonstersLightDungeon` task's full 3 points as "will complete today" even though the character was stuck
  at 6-8/10 with the dungeon's 1-attempt/hour cooldown making 10/10 unrealistic before midnight. That inflated
  `expected` past the chest's 20-point requirement, so `plan()` concluded the chest was already covered by
  "natural" progress and never selected beer – a silent, permanent lock for the rest of the day, not a timing
  issue. Fixed by dropping `FightInDungeons`/`DefeatMonstersLightDungeon` from `natural_points()`'s optimistic
  set (Arena and City Guard stay – the bot retries both every cooldown with no cap on attempts, so those reliably
  land; dungeon tasks don't). New test `open_dungeon_task_does_not_block_a_chest_reachable_without_it`.
  **Verified live after the release rebuild (2026-10-08 ~21:50):** 9/11 characters (Filminy, Mimimimi11, Mrožik,
  Květoš, PajaRizz, Pjotr, Pagan, Novotné, Chlamydie) drank the beer and claimed daily chest 3 within seconds, no
  errors, no unexpected mushroom loss (mushroom watchdog never tripped). Sanek and Wecros drank the beer
  (`[tasks] Drinking a beer` logged) but chest 3 claim hadn't shown up yet as of the last check that day –
  most likely the same server-sync delay seen earlier with `ClaimNewCustomerPack` (it should self-resolve on a
  later pass; re-check their logs next session and confirm `Claiming the daily chest 3` eventually appears).
- **`SF_ACCOUNTS` normalized for consistency (2026-10-08):** every entry now follows `login|password|character`
  (optionally `|alt_login`), username first, e-mail as the 4th-field fallback, wherever `roster.md` records both
  as genuinely distinct identifiers (Filminy, Mimimimi11, Květoš, Chlamydie joined Sanek/Pagan/Novotné in this
  pattern). Left as a single e-mail-only field for Mrožik/Wecros/PajaRizz, where the "username" in `roster.md` is
  just the e-mail's local part, not a separately known login – adding it as a 4th field would just duplicate the
  same credential, no real fallback coverage gained.

## Bugs found and fixed tonight (2026-10-08), all live on TestChar1
- **City Guard was starving the Tavern of fresh Thirst for Adventure.** After a shift ended, "Tavern done" was set
  true merely because the Tavern had been *skipped* (character busy with City Guard), not only when it was
  genuinely *attempted* and nothing was affordable – so a new shift started immediately even with 100 min of
  freshly-reset ALU sitting unused. Fixed in `main.rs`'s main loop.
- **Guild could have switched every day forever**, never letting the character reach the 24 h needed for guild
  battles. Added `MIN_TENURE` = 3 days before another switch is even considered, on top of the existing "Instructor
  ≥ current + 10" margin and the once-a-day check (`src/guild.rs`).
- **The app window's controls did nothing at all** (switches, Start all/Stop all) – root cause: the window loaded
  `app.html` over `file://`, and Chromium/WebView2 treats every `file://` page as its own unique, untrusted origin,
  silently breaking `window.ipc` injection and the dashboard iframe (no exception, nothing in the log). Fixed by
  serving over a custom `app://localhost/…` protocol (`wry`'s `with_custom_protocol`) instead. Devtools are now
  enabled (right click → Inspect / F12) and IPC errors show as a red bar, as a safety net.
- Task chest logs showed raw `Silver 5200` instead of gold; now goes through the existing `report::reward()` helper
  like everywhere else.
- Decided **not** to implement the ad-based shop reroll (`docs/shops.md`): `AdvertisementsCompleted`'s response
  includes a `trust_counter` field, almost certainly anti-fraud/bot-detection telemetry from the ad network – not
  worth the risk for a minor convenience.

## Verified live tonight (see each doc's "Verification status" table for detail)
Potions (drink from backpack, stock purchases) · shops (gold-only, mushrooms unchanged, shop slot refresh, spin
cost) · guild (decision logged, a real switch happened) · City Guard pay · shell game (does win, not just lose) ·
Goblin Gleeman chest claims + attribute-task counting · session-loss auto-relogin (unprompted, worked cleanly).

## Still pending verification (time-gated, nothing to do but wait and check the log)
| What | When | Record in |
|---|---|---|
| Guild battle sign-up actually succeeding (24 h membership + now 3-day tenure gate) | a few days into a guild membership | `docs/guild.md` |
| Daily report + simulated duels actually firing at 23:40/23:50 on a day the bot runs that long | any evening the bot is left running | `roster/README.md` |
| Potions: `RemovePotion`, replacing a smaller active potion (needs a full backpack) | whenever it happens | `docs/potions.md` |
| Hourglasses bought while spinning: backpack item or straight to the counter? | next spin that offers one | `docs/shops.md` |
| Lucky-coin wheel spin actually counting for the Gleeman task | next time it's needed | `docs/tasks.md` |
| Hall of Fame hunt (class/bare-hands fight tasks) end to end | next time such a task is open late in the day | `docs/tasks.md` |
| Free deal at the Mushroom Dealer (`ShopCheckout`/`ShopCatalog`) | next brand-new character | `docs/daily-rewards.md` |
| Sanitary +20/−5, Revealing Lady bonus hypothesis, 2nd expedition boss reward | whenever they come up | `docs/expeditions.md` |
| City Guard 23:00 checkpoint actually caps a shift there + bridging shift starts on a no-beer day | next full day the bot runs, after a release rebuild | `docs/city-guard.md` |
| Staleness fix: beer drunk near the checkpoint lets the Tavern run before a new shift starts | next time beer lands close to 23:00 | `docs/city-guard.md` |
| Hourglass skip (`ExpeditionSkipWait{Glass}`) fires only in a genuine midnight-crunch case | next time bonus ALU is stranded late in the day | `docs/city-guard.md` |
| Attribute cost table/self-correction (`src/attributes.rs`) against real purchases; surplus-gold buying actually triggering | next character that buys several attribute points, or piles up 5×+ the shop reserve | `docs/tasks.md` |

## Open questions for the user
- Does a gem in the Assassin's off-hand (Shield slot) count double like a weapon gem? Unknown (user 2026-10-16), tracked in `docs/todo.md`; `gems::weapon_socket` ignores the Shield slot until known.
- Epic items are never sold → the backpack fills up over time (in the TODO, no decision yet).
- Unmapped expedition missions: merman, riding, lovebirds (`docs/expeditions.md`).
- Attribute-purchase key for the challenge (which stats, how split) – not decided yet.
- `Chlamydie` (Druid): whose character is this (Bacilek/Novotné/Radek/other)? `roster/roster.md`.

- **City Guard checkpoint + hourglass safety valve for beer's bonus ALU (decided and implemented 2026-10-08):**
  resolves the previously-open question about beer drunk during a City Guard shift wasting its bonus Thirst for
  Adventure past midnight. User's refined proposal: split guard coverage at a 23:00 checkpoint instead of
  shortening it outright (`guard::guard_hours` – a shift starting before 23:00 now caps there; one starting
  at/after 23:00 still rides to 00:00–00:59 as before, which automatically produces a "bridging" shift to the new
  day with zero extra code on a day beer was never needed – no guaranteed pay loss). Also found and fixed, as a
  prerequisite: a same-pass staleness hazard where `guard::run` trusted the `tavern_done` boolean computed at the
  *top* of a main-loop pass, so a beer drunk later in that same pass (via `tasks::run`) could still get buried
  under a freshly-started guard shift; fixed by re-checking `gs.tavern.thirst_for_adventure_sec` fresh right
  before `StartWork`. For the residual case where bonus ALU still ends up stranded with too little real time
  before midnight (e.g. beer drunk during the bridging shift itself), the user explicitly approved a narrow,
  scoped exception to "never use hourglasses": `tavern::should_skip_wait_with_glass` sends
  `Command::ExpeditionSkipWait { typ: TimeSkip::Glass }` (newly whitelisted in `safe.rs`, `TimeSkip::Mushroom`
  stays forbidden) instead of sleeping through an expedition's `Waiting` stage, but only within a conservative
  15-min safety margin before midnight. What exactly happens to an in-progress expedition right at the midnight
  reset is unknown/unverified – the margin is deliberately conservative to stay clear of finding out live. See
  `docs/city-guard.md` for the full writeup and `docs/precedents.md` for the dated decision. **Needs a release
  rebuild and a full live day to verify** – nothing about this has been observed running yet.

- **Daily report + duel round now catch up a day the bot was switched off for entirely (2026-10-09, user
  request):** answered the user's "what if I turn the bot on only at 5am instead of 23:40/23:50" question –
  confirmed `roster::due()`/`tournament::due_today()` only ever checked "today", so a fully-missed window meant
  that day's `history.csv` row, `days/<date>.json` snapshot and `tournament/<date>.json` duel round were lost
  for good (a permanent gap in the dashboard chart), not just delayed. User's reasoning for why backfilling is
  still accurate: nothing happens to a character while the bot isn't running, so the state at whatever moment
  it comes back next IS that missed day's real end-of-day state (gains show as 0, which is also correct).
  Replaced `roster::due()`/`tournament::due_today()` with `overdue_days()` in both modules (scans for the most
  recent `.final` marker, returns every date from the day after it up to yesterday – always overdue regardless
  of time of day – plus today once its own report time has passed). `write_day`/`run` now take an explicit
  `date` parameter (was always `Local::now().date_naive()`) so a past date can be backdated the same way
  `write_day0`/`run_day0` already backdate Day 0. `main.rs`'s main loop now loops over `overdue_days()` instead
  of a single today-or-nothing check, processing multiple missed days in one pass, oldest first, if needed.
  Only covers "the whole app was off" (all characters frozen together, so comparing one's current state across
  them stays apples-to-apples) – an individual character toggled off while others kept running is a different
  case, not handled here. New unit test `overdue_days_backfills_past_but_not_future` (`src/roster.rs`); no
  automated test for `tournament::overdue_days` (would have to touch the real, shared `roster/tournament/`
  directory to verify, too risky to script against live data – left for live verification instead, see
  `roster/README.md`'s Verification status table). **Needs a release rebuild and a live gap to confirm.**
- **Guild battle sign-up retry interval 1 h → 4 h (2026-10-09, user request):** checked in on a status question –
  all 11 challenge characters had their daily chest 3 (max, 20 pts) + all 3 event chests open, no mushroom-watchdog
  trips, no connection errors. Only noise: `[guild] Sign-up failed: not 24 hours member` repeating for Novotné
  faster than the intended hourly throttle – traced to a reconnect (`Logging in...` again at 23:07:56, ~10 min
  after a failed attempt) resetting the in-memory `LAST_FAIL` state (`src/guild.rs`), not a logic bug in the
  throttle itself. Since the server-side reason doesn't change until the character hits 24 h membership anyway,
  bumped `RETRY_SEC` 3600 → 14400 (4 h) to cut down the noise; left as in-memory (not persisted across
  reconnects/restarts) since those are rare. See `docs/guild.md`.
- **Fixed Mimimimi11 missing from the dashboard's winrate chart/movers feed and wrong (grey "Other") matrix
  color (2026-10-09, user report):** `roster/roster.md`'s table had the nick spelled `MimiMimi11` (capital M
  mid-word), while the actual roster directory/`.env` character name is `Mimimimi11` (capital M only at the
  start) – confirmed by `roster/Mimimimi11/` on disk and consistent usage everywhere else (`docs/status.md`
  prose, dashboard JSON). `tournament::participants()` reads nicks straight from `roster.md`, so the daily
  win-rate map was keyed `MimiMimi11` while `roster::write_dashboard` looks characters up by their directory
  name `Mimimimi11` – an exact, case-sensitive string match that never hit. Effect: `winrate` stayed `null`
  for every day → filtered out of the chart (`v!=null` checks) and the movers/"changes" side panel (`!isNaN`
  checks on a null-derived NaN), and in the head-to-head matrix `classOf()` (keyed off the same nick) found no
  matching character, so it fell back to the generic `--Other` grey instead of Paladin gold. Fixed by
  correcting the nick in `roster.md` to `Mimimimi11`; also fixed the same stale casing in `src/roster.rs`'s
  `demo_dashboard` test data for consistency. Not touched: already-written `roster/tournament/2026-10-07.json`
  and `2026-10-08.json` still have the old casing baked in, so those two historical days will keep showing a
  gap for this character; every day from today (`2026-10-09`) onward regenerates with the corrected nick and
  should line up normally. **Needs the next daily report/dashboard regen to verify live.**

## Next steps (not started)
- Add PajaRizz + Chlamydie to `.env`'s `SF_ACCOUNTS` (blocks `MrozikMarta@seznam.cz|mrozikChall1|Mrožik` already
  fixed; PajaRizz capitalization confirmed as `PajaRizz`).
- Start characters one at a time from the app (TestChar1 first, already proven tonight), watch each for issues
  before adding the next.
- Write `roster/start.txt` (day 1 of the challenge) once all characters are confirmed stable.

- 2026-10-12: guild retry every 5 min while guildless (PajaRizz was left without a guild after a failed join). ⏳ verify live (`[guild] Joining …` lines). Open: whether to hold new expeditions until a guild is joined.

- 2026-10-12: "Run end of day now" progress shows names of characters still working and reloads the charts when all reports are written (was marked done too early). ⏳ verify after a release rebuild. Pre-existing failing test: `tavern::tests::expedition_shortest_then_easiest`.

- 2026-10-12: shops – changed wares (hand reroll, relog) trigger the full pass again (`shops::wares` fingerprint). ⏳ verify live. Fixed the stale test `expedition_shortest_then_easiest` (Merman got mapped, Cupid now stands in for "unmapped"); all 65 tests pass.
- 2026-10-12: dashboard skips TestChar* folders for good; chart legend = character name only. Release built, the user starts the bot.
- 2026-10-12: Build A Friend mapped (+5 / −5, user). Release built, the user starts the bot.
- 2026-10-12: (1) "Why up?" guild reason now shows `Joined the guild X (Instructor/Treasure 30/30)` (new snapshot field `guild_bonus`; only days written after the rebuild have it). (2) Arena highlights: found that NO fight was ever saved (combat log not in the `Fight` response); added an `Update` + retry in `arena_highlights::maybe_mark`. ⏳ verify `[arena] Marking fight` appears after a release rebuild; if not, the log-fetching command is unknown (needs a browser capture).
- 2026-10-12: one-off tool `src/bin/befriend.rs` (NOT part of the bot): every challenge character adds all the others + `--also Bacilek31` as friends (`PlayerFriendSet:<id>/1`, sf-api `SetPlayerRelation`, verified by the user's capture: the response carries `friendlist.r:id,name,guild,level,relation,…`, no confirmation needed). Dry run by default, `--go` sends. Needs the bot stopped. See `docs/controls.md`.
- 2026-10-12: befriend tool run: all 12 characters are mutual friends and all added Bacilek31 (143 added, 0 failed). Release build made after that (bot not running at the time).
- 2026-10-12: user sent fortress attack / soldier training captures (docs/fortress.md); waiting for what he wants automated.
- 2026-10-12: fortress soldiers + one-soldier attacks + counter-attacks implemented (`fortress::military`, whitelist + tests in safe.rs). ⏳ needs a release rebuild and a live check on a character with Barracks (watch `[fortress]` lines). Correction: the 7k numbers in the attack response are fortress ranks, not loot.
- 2026-10-12: fortress: loot threshold = 2× soldier cost, counter-attacks oldest first; user confirmed an attack always consumes the soldier and the training cost is per soldier. Release built, the user starts the bot.
- 2026-10-12: gem mine capture (collect gem, socket into a necklace via PlayerItemMove) saved in docs/fortress.md; waiting for what the user wants automated.
- 2026-10-12: Gem Mine automation (`src/gems.rs`: start/collect/socket per the user's rules, whitelist + tests in safe.rs). ⏳ needs a release rebuild; please send the REQUEST line of the socketing PlayerItemMove to confirm the shape. Watch `[gems]` lines.
- 2026-10-12: Arena highlight thresholds raised (see docs/arena-highlights.md); saving works (10 fights saved by 08:00). Release built, the user starts the bot.
- 2026-10-12: gems: collected-gem marker also on disk (gem_collected.txt); user: replacing a gem in a filled socket should be allowed, socketed gems cannot be removed (nothing to handle).
- 2026-10-12: user facts: loot can exceed the storage cap (19k wood / 7k stone vs 6k/2k caps), build time is the only bottleneck, Woodcutter/Quarry look obsolete from Fortress 4 / Barracks 1 – planner change proposed, awaiting his decision (docs/fortress.md).
- 2026-10-12: fortress planner rewritten (Fortress 5/6 + Academy, no Woodcutter/Quarry prerequisites, Treasury half), gem-aware item comparison + keep-for-gem (inventory.rs), epic alerts (shops.rs, inventory.rs), gems into stored items. All unverified live, needs a release rebuild. HoK waits for the user's update.
- 2026-10-12: free opponent change in fortress attacks (once/5 min, guarded), gem facts verified (attributes exclude the gem; backpack target for the socketing move confirmed by the user). Release built, the user starts the bot.
- 2026-10-12: Scrapbook (docs/scrapbook.md): spare Arena fights vs opponents wearing missing items (after the 10 XP wins, tasks first), fill-% chart metric in the dashboard, % on the character card. ⏳ needs a release rebuild; our % differs from the in-game % (calibration open).
- 2026-10-12: "Attack me" button in the app window: all bots look up Bacilek31 in the Hall of Fame and attack him (ahead of every other hunt and of the Arena XP fights) so his honor/rank sink; docs/arena.md. Release built, the user starts the bot.
- 2026-10-12: attack-me tested: works technically but the bots lose to Bacilek31 (3 fights: 2 losses, 1 win), so it cannot lower his honor; user switched it off. Decision pending on keeping/removing.
- 2026-10-12: scrapbook % now follows the game's profile (items+monsters)/2600 (fit of 5 profiles); chart/card/day files updated, ⏳ exact D needs 2-decimal profile values. Release built, the user starts the bot.
- 2026-10-12: scrapbook D pinned to 2506 (chart/card now match the game profile); HoK upgrade automated (instant, only when no build runs). Release built, the user starts the bot.
- 2026-10-12: scrapbook analysis (docs/scrapbook.md): dedicated hunt blocked all day by event/daily fight tasks; all hunts now prefer opponents wearing missing items. Release built, the user starts the bot.
- 2026-10-12: task hunts (class, HoF, bare hands…) now ride along with the scrapbook (most missing items among the weaker candidates, up to 3 pages); user allowed it for the Ruffian event. Release built, the user starts the bot.
- 2026-10-12: Quests tab in the app (docs/controls.md): per-character daily + event quests, chest bars, unfinished tasks; data from roster/<char>/quests.json. Needs a release rebuild + a look at the real window.
- 2026-10-12: Quests tab hides characters with all chests opened; inventory (with sprites) in the character card. Needs a release rebuild + a look at the real window.
- 2026-10-12: found + fixed: with the 10 XP wins done the loop slept 30 min although hunts use the Arena cooldown (hunts ran every 30 min); now it wakes at the cooldown end when a hunt is wanted (docs/architecture.md). Release built, the user starts the bot.
- 2026-10-12: a task list with all chests opened is no longer hunted and its Quests-tab section is hidden (Mrožik/Květoš event). Release built, the user starts the bot.
- 2026-10-12: fortress attacks only on targets with soldier_advice <= 1 (else counters / free reroll); Quests tab tasks show x/y only (bars stay for the chests). Release built, the user starts the bot.
- **Fortress no longer waits for the shop pass (2026-10-17, user):** builds, Hall of Knights, Barracks planning (`barracks_due`) and gem searches run the whole day, also during expeditions (the ~5 min military wake-up calls `fortress::run`). Compiles, 90 tests. Needs a release rebuild (bot exited first). Watch: Mimimimi11/Sanek start their Laborers' Quarters/Treasury builds soon after restart; gold is no longer reserved for items before a build.
- **Potions reworked (2026-10-17, user):** no stock in the backpack; secondary potions sold at once; wanted kinds main > Eternal Life > CON > Luck are drunk (replacing a weaker active one, a bigger one replaces/extends) or sold when smaller; shop buys only potions that are drunk immediately, also replacing a smaller active one with free space. 90 tests green; needs release rebuild. Watch `[potions]` log lines for sell/drink loops and gold spent on upgrades of potion size.
- **Inventory trainer tab written (2026-10-17, user request):** app tab with endless seeded inventory scenarios (active potions show days left); answers go to `roster/trainer.jsonl`. Needs a release rebuild (app.html is embedded). Next: user answers, Claude derives rules, see `docs/trainer.md`.
- **Release built 02:53 2026-10-17** (stuck popups, no epic popup, fortress/gem mining all day, potions rework, Inventory trainer tab with bot comparison).
- **Stuck popup fix (2026-10-17):** Gone With the Wind steps (raw ids 191–193) no longer raise popups (`missions::KNOWN_UNNAMED_IDS`); other unknown encounters: one popup a day in total. Release built, the user starts the bot.
- **Gem marks enlarged a bit (2026-10-17, user):** worn 18 px (was 12), backpack 15 px, empty ring 13 px. Needs the release rebuild.
- **Release built 03:04 2026-10-17** (visual Inventory trainer, Druid INT fix, Gone With the Wind popup fix, larger gem marks).
- **Trainer analysis implemented (2026-10-17):** slot bonus in item comparison (`inventory::slot_bonus`, `replaceable`), free sockets before replacing Luck (`gems::choose_socket`), smaller potions kept (`potions::Pressure`), trainer mirror updated. 92 tests green. Needs a release rebuild. Watch `inventory.log`: epics staying in the bag next to a worn socket item, a kept item with a secondary gem getting the gem.

- 2026-10-29: alerts dialog got "Vyřešit vše" and Enter-to-submit in the note textarea (needs a visual check after the next release build); see docs/alerts.md.

- 2026-11-13: ALL 12 characters sit at Pyramids of Madness (dungeon 9) 9/10; finishing it unlocks dungeon 10 (user), and with level ≥125 the Tower, Game of Dice, companions' gear and Gem Mine upgrades hang on it. `[dungeons] No open dungeon` is logged every pass although it is open at 9/10 = suspected bug (mirror fight as 10th enemy not picked up), UNDIAGNOSED, see `docs/dungeons.md` "Dungeon 9 is the gate". Top priority next session.
