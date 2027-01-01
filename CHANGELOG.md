# Changelog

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
