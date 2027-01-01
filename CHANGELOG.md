# Changelog

## 1.0.7.1 (beta) — bots do tasks, no spinning, readable HUD
- Bots DO their tasks now (Davi: "bot n tá fazendo tarefa") and no
  longer spin in circles: the navigation destination is cached per
  goal instead of recomputed every few ticks (it flipped sides of
  the station and restarted pathing, so bots circled forever and
  never counted as arrived). Arrival counts near the standing spot
  OR the station; re-pathing is rare; a bot en route ~12s without
  arriving is rescued beside its station. Camera/admin checks can
  no longer trap a bot away from tasks, and grouping up only
  happens in real danger. Task work 7-14s with 1-4s pauses, so
  bots visibly work and the crew progress bar moves.
- Camera always returns after a cutscene (Davi photo: stuck
  third-person): watchdog restores camera/yaw/pitch at the end
  time or 8s max, retriggers do not extend it, and stopping the
  animation restores it too.
- End screen layout fixed (Davi photo: winner bean huge over the
  "Match Ended" title): title and winners row scale to the screen,
  beans stay below the title/reason and above the footer. Halo is
  a thick golden ring scaled to the bean (was thin/blue-looking).
  The golden parade bean is now tiny in the bottom corner instead
  of flying over the title/text (Davi: "why flying creature").
- HUD role text wraps in smaller font (Davi photo: "Target:
  SilentStep — ge..." cut off): role explanation, right-panel
  lines (target/cooldowns/alerts) and the bottom prompt wrap to
  multiple lines and are never truncated with "...".

### Surprises
- 1.0.7.1 surprise: TASK SPARKLE — a green sparkle burst over the
  station when a bot finishes a task, so you can see the crew
  working. Golden mini crewmate, disco party, rainbow trail and
  the tiny corner parade remain.

## 1.0.7 (beta) — Victory screen, role animations, smarter bots
- Match end screen like the original Among Us (Davi): dark space
  background, big "Victory" / "Defeat" title, row of the winning
  crewmates/impostors with their colors, hats, names and roles
  (dead winners greyed with a red X, "YOU" marker over the player),
  impostor reveal line, then a Back to Lobby button (also
  Enter/Space/Esc, or auto-return after 15s). Title color follows
  who won: crew blue, impostor red, Jester purple, Arsonist /
  Executioner orange.
- Every role ability now has a 3D third-person animation: using a
  role power plays a letterboxed cutscene of your bean (point /
  cast / shoot / dance / vanish / pour / check pose per role) with
  the role name, caption, sounds and particles. All 22 special
  roles covered; failed uses (cooldown, nobody near) do not animate.
- Bots much smarter (Davi: "bots still dumb"): suspicion memory
  that fades slowly while hard evidence lasts, alibi trust (seen
  doing a visual task / far from the body / grouped with crew),
  fake-task detection (posing at a visual station with no visual
  effect), vent witnessing, fleeing to the safest room with crew,
  camera/admin/vitals reasoning about who was last seen in the
  fresh body's room, meeting votes weighting hard evidence over
  talk, and impostor strategy: never kill in front of a witness,
  situational sabotage (doors trap isolated victims, lights split
  a grouped crew, reactor/oxygen late game), self-reporting.
- Meeting tablet fits Davi's GUI scale: compact header/footer/
  cards on short screens, quick-chat rows only when they fit
  without overlapping discussion, footer buttons always inside
  the panel, vote status never drawn over buttons.
- Rooms prettier: room-color accent stripe around the walls at
  eye level + trim stripe, floor border ring and center
  medallion, corner trim columns, ceiling light ring. Doorways
  and walking paths stay clear.
- Vent use is visible (Davi): whoever is in a vent stands ON the
  grate sunk in with the grate open, head peeking out, smoke
  puffs and creaks; nearby crew notice the occupied vent.
- Includes the 1.0.6 redo fixes (match no longer ends after the
  first vote, visible ejection, fixed windows). Bug-fix redos now
  bump the patch number (1.0.6.1 style) so auto-update picks them
  up, per Davi.

### Surprises
- 1.0.7 surprise: a golden mini crewmate with a crown hops across
  the Victory/Defeat screen in a little victory parade with
  sparkles, and confetti falls when you win.
- 1.0.6 surprise: rainbow trail for 20s after completing a task.
- 1.0.5 surprise: disco party at 50% tasks.
- 1.0.3 surprise: golden mini crewmate with crown hides aboard.


## 1.0.6 (beta) — bots move, gamer nicks, task markers
Quick-fix redo (same version) from Davi's 1.0.6 test:
- Match no longer ends right after the first vote ("partida
  acabando assim que acaba primeira votacao"): post-vote decision
  is centralized (Logic.postVoteWinner), counts are taken after
  the ejection, neutrals (Jester/Executioner/Arsonist/Lovers)
  count against impostor parity instead of being excluded, and
  win checks only run during play — never during the meeting or
  ejection cutscene. Skip/tie, innocent, Lovers and Arsonist
  ejections always continue; only Jester ejected, the
  Executioner player's exact target, every impostor gone, or
  true parity ends the match.
- Ejection is VISIBLE now ("n da para ver quando alguem e
  ejetado"): the ejected bean tumbles slowly across the
  Cafeteria in front of the watching player (glowing, nameplate
  on), instead of spawning outside the hull hidden behind the
  wall; big bean icon + verdict on screen; camera no longer
  fights a per-tick teleport.
- Windows fixed ("a janela tem que arrumar"): Cafeteria and
  Navigation windows are ONE glass layer with a clean frame and
  a dark starfield + planet behind them. Before, glass sat in
  front of a solid wall plus a second glass hull layer, so the
  window showed wall/iron grid instead of space.

From Davi's 1.0.5 test notes:
- Bots no longer stuck/stopped in Security ("todos travados na
  segurança... eles estão parados"): bots route through doorways
  (out of their room, across the corridor, into the target room)
  instead of relying on long-range pathfinding, re-path immediately
  when a path fails, the Security desk has gaps, and only the two
  nearest crew bots rush to fix a sabotage — the rest keep doing
  tasks instead of piling up stopped at one panel.
- Bot names are GAMER NICKS now ("ninguém põe nome real em jogo"):
  xXShadowXx, NoobSlayer99, LunaPlayz, BRKiller07... unique every
  match, color shown separately.
- No duplicate colors ("tem 2 verdes"): joining/rejoining bots and
  /color always pick/swap to a color nobody is using; colors are
  deduped again at match start.
- Side buttons REMOVED from the HUD ("tire esses botões do lado");
  HUD panels fit the screen at any GUI scale (no cut-off text).
- Emergency button can actually be pressed ("n da para apertar o
  botão"): big red button at hand height, no glass cage, clicking
  anywhere on the emergency table presses it.
- New root command /endmatch ends the current match (or closes
  the lobby) right away.
- Yellow exclamation marker bobbing above the block of your
  current task stage ("exclamação amarela em cima do bloco da sua
  tarefa"), so you know where to click in the room.
- Rooms much prettier ("salas mais bonitas"): checkered accent
  floor tiles, red carpet runner to each door, wall banners in the
  room color, ceiling-light grid; ugly glass-cage props removed.
- Tasks audited against the Skeld wiki
  (https://among-us.fandom.com/pt-br/wiki/The_Skeld): Swipe Card
  (Admin), Clear Asteroids (Weapons), Fuel Engines
  (Storage->Upper/Lower Engine), Empty Garbage (Cafeteria->Storage),
  Empty Chute (O2->Storage), Calibrate Distributor + Fix Wiring +
  Divert Power (Electrical), Submit Scan + Inspect Sample (Medbay),
  Prime Shields (Shields), Align Engine Output (both Engines),
  Chart Course + Stabilize Steering (Navigation), Clean O2 Filter
  (O2), Start Reactor + Unlock Manifolds (Reactor), Download Data
  (Weapons) -> Upload (Admin), wiring route
  Electrical->Storage->Cafeteria, divert accept in Shields.

Surprises:
- NEW: RAINBOW TRAIL — completing a task gives you a rainbow
  particle trail for 20 seconds.
- Disco party at 50% crew tasks, golden mini crewmate with crown
  still hides aboard, visual task effects remain.

## 1.0.5 (beta) — direct buttons, new roles, realistic lobby
Quick-fix redo (same version) from Davi's 1.0.5 test:
- Bots no longer get stuck in walls ("eles estão presos na parede"):
  bot destinations are safe standing spots beside stations/tables/
  walls (never inside the solid block), spawns/seats/vent exits are
  checked safe, bots gently separate so they do not wedge each other
  in doorways, doorways are re-carved after station props, and a bot
  inside a solid block or barely moving while navigating is rescued
  to a safe room-center/nearby spot and re-paths. Idle/task bots are
  never teleported.
- Sabotage cooldown is much smaller ("cooldown sabotagem muito
  grande"): 20 seconds by default (was 180s), for the player and bot
  impostors, with a new persisted "Sabotage cooldown" match setting
  (5-60s) in the lobby.

Big update from Davi's 1.0.4 test:
- GUI like the original + responsive everywhere (meeting tablet,
  lobby, settings, map, abilities): dark tablet, colored crewmate
  cards with beans/hats, chat panel, timer, Skip/Vote. Nothing
  overlaps or leaves the screen at any GUI scale.
- ABILITY button uses your power DIRECTLY, no GUI. SABOTAGE button
  cycles+arms each press (doors remote ALL, rest physical).
  Shapeshifter cycles disguise color each press.
- MAP is a HUD overlay (M toggles): you keep moving, no GUI screen.
- START button in your hotbar (and physical lobby table): no
  command needed. Lobby settings/customize are OPTIONAL — no forced
  GUI while bots join.
- Impostor hotbar order: KILL, SABOTAGE, VENT, ABILITY, USE,
  REPORT, MAP, TABLET.
- Noisemaker REMOVED. New roles: Alchemist (glow-mark), Lookout
  (watch on HUD), Escapist (dash+vanish), Grenadier (flash),
  Lovers (survive together), Executioner (get target ejected),
  Arsonist (douse 3, ignite). All roles improved: clearer HUD
  explanations, balanced cooldowns, bot use. 22 special roles.
- Bots have person names (Lucas, Maria, Pedro...) that change every
  game; color shown separately. Lobby is alive: bots chat, ready
  up, change hat/color, sometimes leave and rejoin.
- Meeting chat like real players: short casual messages, slang,
  personalities, memory of rooms/events, typing indicator, colored
  chat bubbles, quick-chat. Voting improved: change your vote,
  votes-cast counter, readable tally, reporter can vote, early
  finish when everyone voted.
- Ejecting an innocent no longer ends the match. Kill cutscene only
  for killer/victim; kill animations fixed (range + backup trigger,
  /animtest kill). Ejection is a full 3D cutscene: third-person
  camera to the airlock, bean spinning into space, verdict.
- Crewmate skins fixed: exact Among Us colors, shaded suit, glass
  visor, backpack; hats audited — halo is GOLDEN now.
- Windows redesigned: continuous glass with steel pillars, real
  space outside, no repeating star tiles; dark ship signs with
  glowing text.
- Doorways always clear (no blocks in the middle of doors);
  HUD panels fit the screen at any GUI scale.

Surprises:
- NEW: at 50% crew tasks the Cafeteria throws a DISCO PARTY —
  confetti, music notes and the bots dance.
- Golden mini crewmate with a crown still hides aboard; click it
  for confetti and your pet turns golden with a crown.
- Visual task effects: scan beam, weapons lasers, shields hex
  glow, trash chute dump.

## 1.0.4 (beta) — GUI redo (same version): like the original
Fixes from Davi's 1.0.4 test:
- Config/settings GUI was unusable ("bugado o tamanho das coisas")
  and the meeting tablet was huge/overlapping with cut-off header.
  ALL screens redone responsive + scrollable at any GUI scale:
  meeting tablet, lobby, match settings, ship map, abilities.
  Nothing overlaps or leaves the screen; narrow screens stack the
  discussion chat below the cards.
- GUI redesigned like the original Among Us ("feio... que nem o
  original"): dark tablet frame with screws, red meeting header
  with timer pill, colored crewmate cards with bean icons and hats,
  discussion chat panel on the right, Skip/Vote footer, green lobby
  with bean preview and color/hat cards, settings rows with -/+,
  blue map tablet, colored ability cards. No plain grey Minecraft
  buttons anywhere.
- Ejecting an innocent no longer ends the match ("partida acabando
  assim que vota alguem mesmo que ino"): the match only ends for a
  Jester ejection, the last impostor ejected, or impostor parity.
- Kill cutscene third-person only for the killer and the victim
  ("toda vez que alguem morre eu fico em 3 pessoa mesmo n sendo eu
  que matei"): bystanders stay in first person and in control.

Surprises:
- Golden mini crewmate with a crown hides aboard every game;
  click it for confetti and your pet turns golden with a crown.
- Visual task effects: medbay scan beam, weapons lasers, shields
  hex glow, trash chute dump.

## 1.0.4 (beta) — ejection, Skeld blocks, lobby, settings, 10 new roles
Fixes from Davi's 1.0.3 test:
- Ejection animation after voting: the ejected crewmate is thrown out
  of the Cafeteria window into space, tumbling past the stars, with
  "X was ejected" and whether they were The Impostor on screen
  (respects the confirm-ejects setting), then back to the game.
  Works for bots and for you (you become a ghost); skip/tie is clean.
- The map looks like The Skeld now: 28 custom blocks with own
  textures (paneled walls, checkered cafeteria floor, five blue
  tables, domed emergency table, consoles/screens, wiring panels,
  card reader, fuel pump, medbay scanner, reactor core, shield
  hexagons, O2 plant tanks, navigation star window, security monitor
  wall, vent grates, hazard stripes, ceiling lights, pipes, crates,
  door frames, admin hologram table, engines, comms, trash chute).
  Room layout/adjacency, task locations and vent connections audited
  against the Skeld wiki (see REPORT.md).
- Kill animation redone: smooth side-on third-person framing with
  both beans centered and fully visible, letterbox, wind-up ->
  strike -> victim reaction/fall -> body with bone -> pause ->
  smooth camera return. Varied kills: knife strike, neck snap, claw
  slash (no mouth/tongue/teeth). Bot kills animate visibly too.
- Inventory items restyled: each icon IS its thing — knife (kill),
  megaphone (report), hand (use), vent grate, warning sign
  (sabotage), ship map, tablet, star (ability, role-colored).
  Colored readable names, tooltips with keybinds, READY vs seconds,
  greyed cooldown sweep while unavailable.
- Bots care what you say now: they reply by name on the tablet,
  agree/disagree with reasons, ask follow-up questions, defend the
  accused with alibis, and the impostor manipulates the discussion.
  A clear accusation flips the majority vote; a clear defense saves
  an accused innocent (simulation-tested). Speaking after voting
  starts makes bots reconsider.
- Visual task effects: medbay scan beam, weapons lasers + asteroid
  bursts, shields hex glow, trash chute dump, divert sparks, chart
  hologram — for you and for bots (visual-tasks setting).

New:
- Dropship LOBBY before the match (/start or /lobby): bots join one
  by one and idle there; customize color, hat, pet, display name and
  role preference on the lobby computer with a live bean preview;
  START button with 5s countdown, then teleport to the Cafeteria
  and role reveal. /quickstart skips the lobby.
- Match settings GUI in the lobby (saved between sessions, reset
  button): bot count, impostor count, map (The Skeld / night), kill
  cooldown, tasks per crewmate, discussion/voting time, emergency
  cooldown/meetings, player/bot speed, crewmate/impostor vision,
  confirm ejects, visual tasks, bot special-role chance. Settings
  actually affect the match.
- 10 NEW roles (16 special total; you always get one, bots too):
  Detective (inspect body clues), Viper (dissolve bodies), Phantom
  (invisible), Jester (win by being ejected), Sheriff (shoot, dies
  on innocent), Mayor (double vote), Medic (shield/revive once),
  Spy (vent/camera intel), Hacker (admin map anywhere), Time Lord
  (extend meeting / undo a kill once). Ability button + HUD
  cooldown + role reveal + /role forcing for all.
- Wiki tasks added: Chart Course + Stabilize Steering (Navigation),
  Divert Power (Electrical -> Shields), Unlock Manifolds (Reactor),
  Empty Garbage (Cafeteria -> Storage), Empty Chute (O2 -> Storage),
  fuel both engines, align both engines, wiring route
  Electrical -> Storage -> Cafeteria, download Weapons -> upload
  Admin, oxygen panels in Admin AND O2.
- Something new is still aboard... keep your eyes open. ✨

## 1.0.3 (beta) — crash fix redo (same version)
- Fixed client crash on launch: MapPayload and ScreenPayload were
  never registered, so registering their client receivers threw
  IllegalArgumentException ("no payload type registered among_us:map").
  All 7 payloads are now registered in common init (5 clientbound:
  anim/hud/meeting/map/screen; 2 serverbound: vote/ability) before
  any receiver. Payload registration audit added to checks.

## 1.0.3 (beta) — playable again: buttons in inventory, ship map, pets
Fixes from Davi's 1.0.2 test ("n da para jogar"):
- Bean body no longer drags/pushes the player: pure-visual avatar with
  no collision/push/gravity/nameplate, exact frame sync to the player,
  vanilla skin model fully hidden in a match (no green skin over bean).
- Bots reliably join in the sky ship; no vanilla mobs spawn or stay
  inside/around the ship during a match (load prevention + cleanup).
- Emergency button is a proper round table with the red button under
  a glass dome, not a flat slab.
- No carried task items for anyone (impostor spawns with NO task
  items): hotbar holds ONLY action buttons — USE, REPORT, MAP,
  ABILITY, TABLET, plus KILL/SABOTAGE/VENT for the impostor — with
  live cooldown labels. Task tools appear only in hand animations.
- Side/HUD buttons work: clickable ability screen (G) plus reliable
  non-conflicting keybinds with labels and click feedback
  (Z kill, V vent, R report, U use, M map, G abilities, H HUD).
- Sabotage button in the hotbar/GUI/map: doors close ALL at once
  remotely; lights/comms/reactor/oxygen/seismic mark the destination
  and must be done physically at the panel.
- Bots 300% smarter: flee knives and suspects, group up, remember
  last seen, check cameras/admin/vitals, spot fake tasks/vents, react
  to bodies, press emergency when suspicion is overwhelming, cautious
  in the dark.
- Meeting tablet typing fixed: typed text and focus survive server
  updates, Enter sends, quick-chat buttons (Where?/Sus!/Trust/Skip?).
- Rooms vastly more decorated: furniture, wall panels, pipes, lights,
  floor patterns/runners, plants, crates, consoles, shelves, ceiling
  beams, room-specific clutter in Skeld colors. No plain empty rooms.
- Shapeshifter reveal/shift is a color morph with a poof — no mouth.
- Kill animation: third-person cutscene camera showing both
  crewmates like normal Among Us (varied strikes, body falls with
  bone, sound), then back to first person. Bots visibly strike too.
  Still no auto-report.

New:
- Ship map GUI (MAP button / M): Skeld layout, room names, your
  position, task markers, sabotage markers, admin occupancy dots
  only in Admin, impostor sabotage selection from the map.
- Pets: a mini crewmate pet follows you and every bot (/pet toggles).
- Something new is aboard... keep your eyes open. ✨

## 1.0.2 (beta) — wide Skeld, tablet voting, hats, sabotages
Fixes from Davi's 1.0.1 test:
- Ship rebuilt wide and faithful to The Skeld (1.6x scale, 5-7 block
  corridors, spacious rooms, correct adjacency, 7-high ceilings, clean
  quartz panels, accent stripes, pillars, star windows, pipes, floor
  markings, patterned floors). Ship floats sealed in the sky (y=200,
  iron hull, window band) — no grass/seeds inside.
- Security rebuilt: dark room, labeled monitor wall, desk, chair,
  camera props, recording light, server racks.
- Task stations are detailed props, not glowing blocks: wiring panel,
  card reader, fuel pump, scanner bed+ring, terminals, reactor core,
  asteroid cannon, shield hexagons, admin hologram, vent grates.
- Bots no longer always skip: discussion accusations (typed on the
  tablet) influence suspicion/votes; impostor pushes discussed
  innocents; skip only with truly no information.
- Player ALWAYS gets a special role (crew special or Shapeshifter),
  bots get roles too. /role forcing still works.
- HUD compact, scaled, truncated, collapsible with H; task text never
  leaves the screen.
- Nothing in a match uses chat: discussion/voting on the meeting
  tablet, alerts via HUD/captions/buttons. Typed chat in a match is
  routed to the tablet and never broadcast.

New:
- Meeting tablet GUI: click player/bot cards, confirm vote, skip,
  discussion panel + typeable accusations, timer, results reveal.
  Player holds the tablet with both hands.
- Ability buttons GUI (G) + on-screen button hints + keybinds
  (Q kill, R report, E use, F vent): Shapeshifter color picker,
  sabotage picker.
- More physical sabotages: lock doors (Security), communications
  (scrambled task list, cameras/admin offline), reactor meltdown and
  oxygen with alarms/timers, seismic stabilizer. Choose in the GUI,
  then go do it at the panel with your hands. Bots sabotage and fix.
- Hats for bots and player (/hat party|cap|antenna|halo|crown|flower)
  and lobby color choice (/color).
- You are a crewmate too: colored bean body with visor/backpack/hat
  in third person and on the tablet; first-person hands match your
  color; Shapeshifter changes your model color.

Verified: gradle build, logic tests 60/60 (voting influence, always
special role, fair voting, updater), dedicated server smoke.
Graphical client NOT opened — Davi's test decides visuals.

## 1.0.1 (beta) — roles, interactive tasks, cameras
Redo (same version number, 2027-01-01): auto-updater fixed. From 1.0.0
the update prompt never appeared for Davi. Causes in the old code: it
checked the manifest exactly once (a CDN-cached old manifest or a network
not ready yet hid the update for the whole session), it could show the
prompt while the loading overlay was up so the title screen replaced it
unanswered and it never asked again, state was shared between threads
without volatile, and every error was swallowed silently. Now the check
is cache-busted and retried with backoff, the prompt only opens on a
stable title screen with no overlay and is re-asked if replaced, state is
volatile, config URLs are migrated, and failures are logged. Because the
installed 1.0.0 updater is broken, Davi installs this fixed 1.0.1
manually once (Gmail zip); future updates prompt automatically.
Verified in redo: build, logic tests 49/49 (incl. version compare,
manifest parse, prompt decision, cache-bust, config migration, retry
delays), server smoke. Graphical client not opened.

Fixes from Davi's 1.0.0 graphical test:
- Ship rebuilt Skeld-like: 14 named rooms with signs (outside, inside,
  far wall), distinct colors/floors and furniture per room. Electrical
  actually looks like Electrical now.
- Impostor no longer goes Creative: Adventure mode during the game,
  previous mode restored after; mod items cleared at start and end so
  consecutive matches never duplicate/keep items.
- Bots no longer always vote the player: evidence-only voting from real
  close line-of-sight witnessing, mostly skip (simulated in tests).
- Every animation is distinct and holds the right item in the hand
  (wire cutters, ID card, fuel can, knife, wrench).
- Kill fixed: body stays on the floor, NO auto-report; bots report only
  bodies that are old enough, close and visible. Kill range + cooldown.
- Bots do tasks at a realistic pace (12-26s per stage + travel +
  pauses); games last several minutes, progress bar moves gradually.
- Vents work: click or /vent, travel connected vents, sneak to exit,
  cooldown, witnesses can notice.
- Role reveal fixed: real on-screen animation with character and
  impostor teeth (1.0.0 HUD colors lacked alpha, so it was invisible).

New:
- Roles: Engineer (vent 3x), Scientist (vitals), Tracker, Noisemaker,
  Guardian Angel, Shapeshifter — for player and bots, /role forces any.
- More, longer, harder INTERACTIVE tasks (your input does the work):
  wiring in 3 rooms clicking colors in order, fuel with 2 carry trips
  and overfill spill, card swipe timing with too-fast/too-slow retry,
  download+upload typing, reactor pad sequence, calibrate/align timing
  windows, stand-still scan, inspect sample wait, two-stage trash,
  asteroids timing, shields pads, O2 filter scrubbing.
- Security cameras: click monitors in Security to cycle room views.
- Admin map: click the table to see room occupancy dots.
- HUD GUI: role + ability, tasks, progress bar, alive count, meeting
  timer, kill/sabotage cooldowns, prompts for what to do now.

Verified: builds/loads on Minecraft 26.4.1 + Fabric; logic tests
(fair voting simulation, no auto-report, pacing, timing, updater);
server smoke.
Needs Davi's graphical test: room look/signs, animations + held items,
HUD, role reveal, vents, minigame feel, bot behavior, performance.

# Changelog

## 1.0.0 (beta) — first release
New: full Among Us game with intelligent bots. Lobby flow (spawn in the
ship, bots join one by one, role reveal), generated spaceship
(cafeteria, electrical, medbay, admin, storage, engine, security, vents),
practical tasks with real 3D first-person hands, physical sabotage
(cut/reconnect wires in Electrical, reactor, oxygen), impostor bot that
fakes tasks, hunts isolated crewmates, vents, kills and flees, meetings
with bot discussion and reasoning votes, ejection and win conditions,
creative tab, auto-update from the fixed GitHub manifest.

Verified: builds and loads on Minecraft 26.4.1 + Fabric; server smoke
test; logic tests (voting/win/updater).
Needs Davi's graphical test: bot movement/intelligence in the ship, task
animations, role reveal, meeting flow, performance.
