# Among Us — project report (anti-lose-the-project)

Creator: oi3rn. Beta. English. Root commands only.
Repo: https://github.com/oi3rn/among-us (releases + fixed update manifest
`among-us-update-manifest.json` in repo root; updater checks
https://raw.githubusercontent.com/oi3rn/among-us/main/among-us-update-manifest.json,
prompts before download, SHA-256 verify, stages .novo, swaps on shutdown).

## Current version
1.0.7 beta (2027-01-01). Original-style Victory/Defeat end screen
(title color by winner: crew blue, impostor red, Jester purple,
Arsonist/Executioner orange; winners row with colors/hats/names/
roles; back to lobby), 3D third-person animation cutscene for
every one of the 22 special role abilities, much smarter bots
(suspicion decay + alibi trust, fake-task/vent detection, safest-
room fleeing, camera/admin/vitals reasoning, evidence-weighted
meeting votes, impostor kill discipline + situational sabotage +
self-report), meeting tablet fitted to small GUI scales (compact
chrome, quick-chat only when it fits, footer always inside),
prettier rooms (accent wall stripe, floor border/medallion,
corner trim, light ring), visible vent use (bean sunk into the
open grate, smoke/creaks, crew notice). Surprise: golden crowned
mini crewmate victory parade + confetti on the end screen.
Manual javac main+client+test OK, LogicTest 228/228 PASS, payload
audit 11/11 registered, English audit clean; graphical client NOT
opened — Davi's test decides visuals/GUI fit/bot behavior.
Previous: 1.0.6 beta (2027-01-01). Doorway bot routing + nearest-2 sabotage
fixers (Security pile-up fix), gamer-nick bot names, unique colors,
no HUD side buttons, pressable emergency table, /endmatch, yellow
exclamation task markers, prettier rooms, wiki-audited tasks,
rainbow-trail surprise. Manual javac + LogicTest 195/195;
graphical client NOT opened.
Previous: 1.0.5 beta (2027-01-01). Direct ability/sabotage buttons (no GUI),
map HUD overlay, START button + optional lobby settings, impostor
hotbar order KILL/SABOTAGE/VENT/ABILITY/USE/REPORT/MAP/TABLET,
Noisemaker removed, 7 new roles (Alchemist/Lookout/Escapist/
Grenadier/Lovers/Executioner/Arsonist, 22 special), person bot
names + living lobby (join/leave/ready/chat/hat/color changes),
realistic meeting chat + improved voting (change vote, tally,
reporter votes), innocent-ejection/kill-cutscene/kill-anim fixes,
3D ejection, skin/hat color audit (golden halo), continuous glass
windows, disco-party surprise at 50% tasks. Quick-fix redo (same
1.0.5): bots stuck in walls fixed with safe standing destinations/
spawns/seats/vent exits, separation, doorway re-carve and unstuck
rescue; sabotage cooldown 20s default (was 180s) + persisted lobby
setting. Graphical client NOT opened by Guide; Davi test decides
visuals/bot movement.
Previous: 1.0.4 beta (2027-01-01). Davi feedback addressed: ejection
animation ("animação de alguém sendo jogado no espaço"), map visual
overhaul with 28 custom Skeld blocks ("crie blocos para parecer
mais"), kill cutscene redo ("animação de matar está ruim"),
inventory icon restyle (each icon resembles its thing), bots that
listen in meetings ("bots ainda n se importam com oq vc fala"),
10 new roles, dropship lobby with customization, full match
settings GUI (persisted), wiki audit of The Skeld
(https://among-us.fandom.com/pt-br/wiki/The_Skeld).
Keeps all 1.0.3 fixes: pure-visual bean avatar, vanilla skin hidden,
bots join, no vanilla mobs, no carried task items, working
inventory buttons/keybinds, sabotage picker (doors remote ALL,
others physical), smarter bots, meeting typing, Shapeshifter no
mouth, map GUI, pets, secret surprise (unspoiled), auto-updater,
payload registration audit (10 payloads, all in common init).

## Wiki audit (The Skeld) — 1.0.4
Matched/improved:
- Cafeteria: beige checkered floor, five blue tables, emergency
  button on the center table under a glass dome, blue walls with red
  stripe at the base, huge north window, spawn point, vent.
- Rooms/adjacency: Medbay+Weapons flanking Cafeteria; Upper Engine /
  Security / Admin / O2 row; Reactor / Electrical / Storage /
  Navigation row; Lower Engine / Shields / Communications south.
  Wide rooms/corridors, signs outside/inside/far wall, sealed sky
  hull with star-window band, no vanilla mobs/seeds inside.
- Tasks: Swipe Card (Admin), Clear Asteroids (Weapons), Fuel
  Engines (Storage -> Upper -> Storage -> Lower), Empty Garbage
  (Cafeteria -> Storage), Empty Chute (O2 -> Storage), Calibrate
  Distributor (Electrical), Submit Scan + Inspect Sample (Medbay),
  Prime Shields, Align Engine Output (both engines), Chart Course +
  Stabilize Steering (Navigation), Clean O2 Filter, Start Reactor +
  Unlock Manifolds (Reactor), Download (Weapons) -> Upload (Admin),
  Fix Wiring route Electrical -> Storage -> Cafeteria, Divert Power
  Electrical -> accept in Shields.
- Vents (connected groups): Electrical/Security/Medbay;
  Admin/Cafeteria/hallway between Shields and Navigation;
  Weapons/Navigation north; Shields/Navigation south;
  Upper Engine/Reactor north; Lower Engine/Reactor south.
  No vents in O2/Communications/Storage (as wiki).
- Visual tasks: scan beam, asteroids lasers, shields glow, trash
  chute (setting-gated).
- Sabotages: lights (Electrical panel), communications (Comms
  panel), reactor meltdown (Reactor), oxygen keypads in Admin AND
  O2, doors close ALL remotely from the sabotage button.
- Room contents: security monitor wall with labeled cameras, admin
  hologram table + card reader, storage crates blocking the middle,
  O2 plant tanks, reactor core columns, shield hexagon wall,
  navigation star window + consoles, electrical wiring wall +
  hazard stripes, engine blocks, comms antenna.
Known gaps (feasible later):
- Map choice is The Skeld / The Skeld (night lighting); no second
  map geometry (MIRA HQ/Polus) yet.
- Divert Power accepts only in Shields (wiki: several rooms).
- Oxygen fix needs one keypad, not both codes.
- Download only from Weapons (wiki: several rooms).
- Ghosts still cannot do tasks; one game at a time, single-player
  focused (bots fill the lobby); bot pathfinding is vanilla nav.

## Davi's design
- Practical gameplay like the pig-cooking reference: real 3D hands doing
  things. Not tycoon. Not Shadow (kept separate in oi3rn/shadow).
- Full flow: spawn in spaceship cafeteria, bot players join one by one,
  roles assigned and revealed like Among Us, tasks assigned, game starts.
- Intelligent bots for solo testing: crewmates do tasks/report/discuss/
  vote with reasoning; impostor fakes, sabotages physically (walks to
  Electrical, cuts wires), vents, kills isolated, flees.
- Every update must add something new.

## Code map
- `AmongUsMod.java` registry, items, creative tab, root commands, callbacks.
- `Game.java` wide sky Skeld (14 signed rooms), lobby, roles, bot
  brains, interactive multi-stage tasks, physical sabotage, vents,
  cameras/admin map/vitals, meetings, fair evidence voting, win/cleanup.
- `BotEntity.java` colored crewmate bot (10 colors/names), poses, body/ghost.
- `Logic.java` pure vote tally / fair crewmate vote / win / pacing /
  body-report and timing rules (unit tested, incl. voting simulation).
- `Payloads.java` anim + HUD payloads.
- Client: `BotModel/BotRenderer` crewmate model; `HandsAnim` distinct
  real 3D first-person animations holding the correct item, HUD GUI
  (role/tasks/progress/cooldowns/prompts), role reveal animation;
  `update/` auto-updater; pure `update/UpdateLogic.java` (main source
  set) holds version/manifest/prompt-decision logic, unit tested.

## Build/test
Java 25, Minecraft 26.4.1, Fabric Loader 0.20.1, Fabric API 0.170.1+26.4.1.
`gradle build`, dedicated server smoke, logic tests, jar inspection,
Portuguese audit. Graphical client not opened in dev environment —
Davi's in-game test decides visuals/bot behavior.

## Known limitations (1.0.4)
- See wiki audit gaps above.
- Graphical client not opened in dev environment; Davi's in-game
  test decides visuals/camera framing/bot behavior.

## 1.0.4 verification
Gradle build OK; logic tests 150/150 (settings, roles, discussion
majority-flip/defense simulation, Mayor/Jester, ejection verdicts,
vent network, kill timing, tooltips, visual tasks, updater, fair
voting); dedicated server smoke OK (mod loads, Done, clean stop);
payload audit: 10 payloads all registered in common init before
receivers; Portuguese audit clean (PT only in accusation parser
input); jar inspected (28 custom blocks + textures, version 1.0.4).
Graphical client NOT opened — Davi's test decides visuals.
1.0.6 quick-fix redo: first-vote match end, invisible ejection
and broken windows fixed (see CHANGELOG). LogicTest 208/208.
Graphical client not opened; Davi's test decides.

## 1.0.7.1
Bots do tasks/no spinning (cached nav destination, arrival radius, rare re-path, stuck rescue, check timeout, danger-only grouping, 7-14s work). Camera watchdog restores after cutscene. End screen beans below title, golden halo, tiny corner parade. HUD role/target/prompt text wraps small, never truncated. Surprise: task sparkle when a bot finishes a task. Graphical client NOT opened; Davi test decides.
