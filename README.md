# Fighter and Forge (Inkstorm)

An online co-op (2–4 players) stick figure brawler that runs in the browser as a single `index.html`.
Describe an original fighter, Claude turns them into a stick figure with a weapon, element and three
special moves on a shared power budget, and the party fights waves of ink enemies.

## Play
The live build is published as a Claude artifact; invite friends from its Share menu
(they need a claude.ai account). Opened anywhere else, the page runs in solo mode with the built-in forge.

## The climb
One level on repeat for now: push right through six mountain zones. Each ambush locks the arena until it's clear,
zone 4 is a machine gun nest you can take over (F) to hold off the next wave, the last zone holds the Warden, and the summit flag loops the climb with tougher enemies. A wipe returns everyone to
the last checkpoint.

## Story and library
The climb opens on a short scene: a kung fu master leaves his wife to do his duty, and the players' fighters take
shape from his spirit. Every forged fighter is saved to a shared library (artifact `db`, collection `fighters`,
plus a localStorage copy) and can be picked to play again.

## Controls
- A / D move, W or Space jump (double jump, hold for height), S drop through / fast fall
- J light combo, K heavy, L launcher (hold to rise with them)
- In the air: S+J dive kick (bounces you off on hit), S+K ground slam; land on a head to stomp and spring
- Shift dash (J during dash: dash strike), U / I / O abilities
- E or ; parry (time it to the swing; staggers and opens a counter window), P or Q ultimate when the meter is full
- Gun and bow fighters shoot with their basic attacks; gamepad supported

## How it works
- Rendering: canvas 2D, procedural stick figure poses, hit-stop, screen shake, weapon trails.
- Multiplayer: the artifact `room` capability, presence only. The in-game peer with the lowest id hosts
  enemies and waves; other players send their hits through presence and simulate their own fighter.
- Character forge: the artifact `sample` capability asks Claude for a JSON spec; `normSpec` clamps it to the
  power budget. A keyword-based forge is the fallback.
