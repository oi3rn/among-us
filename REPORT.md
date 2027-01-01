# Among Us — project report (anti-lose-the-project)

Creator: oi3rn. Beta. English. Root commands only.
Repo: https://github.com/oi3rn/among-us (releases + fixed update manifest
`among-us-update-manifest.json` in repo root; updater checks
https://raw.githubusercontent.com/oi3rn/among-us/main/among-us-update-manifest.json,
prompts before download, SHA-256 verify, stages .novo, swaps on shutdown).

## Current version
1.0.3 beta (2027-01-01, crash-fix redo same version: MapPayload +
ScreenPayload registration in common init; all 7 payloads audited).
Fixes Davi's 1.0.2 "n da para jogar" test:
pure-visual bean avatar (no collision/push/drag, exact sync, vanilla
skin hidden), reliable bot lobby in the sky ship, no vanilla mobs in
the ship, domed emergency table, inventory/hotbar action buttons only
(no carried task items, impostor included), working clickable buttons
+ non-conflicting keybinds (Z/V/R/U/M/G/H), sabotage button (doors
remote-close ALL, others physical), 300% smarter bots, meeting tablet
typing fixed with quick-chat, vastly more room decoration, Shapeshifter
color-morph reveal (no mouth), third-person kill cutscene. New: ship
map GUI, mini crewmate pets (/pet), and something new is aboard.
Updater: cache-busted manifest check with retries/backoff, prompt only
on stable title screen; Davi installs fixed 1.0.1 manually once via
Gmail, future updates prompt.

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

## Known limitations (1.0.1)
- One game at a time, single-player focused (bots fill the lobby).
- Bot pathfinding relies on vanilla navigation inside the generated ship.
- Discussion is chat lines; voting via /vote command.
- Ghosts cannot do tasks in this beta.
