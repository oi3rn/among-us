# Changelog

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
