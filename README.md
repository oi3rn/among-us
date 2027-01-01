# Among Us (beta) — by oi3rn

Among Us in Minecraft with intelligent bots. You spawn in the spaceship
cafeteria, bot players join one by one, roles are revealed like Among Us
(CREWMATE / IMPOSTOR), and the game starts.

- Tasks are practical: right-click stations and do them with your real
  3D hands (fix wiring, swipe card, fuel engine, empty trash, medbay
  scan, download data).
- Sabotage is physical, never from a menu: the impostor must walk to
  Electrical, open the panel and cut the wires to kill the lights.
  Crewmates reconnect them. Reactor and Oxygen panels work the same way.
- Bots walk between rooms, do tasks, fix lights, report bodies, discuss
  and vote with simple reasoning. The impostor bot fakes tasks, follows
  isolated crewmates, sabotages, vents, kills and flees.
- Emergency button, body reports, meetings, voting, ejection, win
  conditions. Play as crewmate or impostor against the bots.

## Install
Minecraft 26.4.1 + Fabric Loader 0.20.1 + Fabric API. Put
`among-us-1.0.0.jar` in your Prism instance `mods` folder. Auto-update is
built in from 1.0.0 (checks the fixed manifest in the oi3rn/among-us
GitHub repo, asks before downloading).

## Commands
- `/start [bots]` — build the ship, lobby, role reveal, play
- `/role crewmate|impostor` — choose your role next game
- `/bots <3-9>` — bot count next game
- `/task` — your task list
- `/sabotage` — how sabotage works (go there and do it with your hands)
- `/meeting` — call a meeting
- `/vote <name|color|skip>` — vote in a meeting
- `/animtest` — test the 3D hands animation
- `/status` — game status

GitHub: https://github.com/oi3rn/among-us
