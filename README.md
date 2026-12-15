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

The sun sinks as you climb: it starts high in a pale sky and ends as a huge red sun behind a gate at the Warden,
just before sunset, with light rays, drifting leaves and swaying grass.

Seven zones now: after the gun nest and the wide arena comes the Ink Tide, a vertical climb up stacked ledges while
ink rises from below (anyone it catches is lost; everyone left must reach the top ledge). The Warden crashes down
with a name card, and when he is nearly beaten the kung fu master from the opening forms from the fighters' spirit and
delivers the final blow. Each zone opens with a title card, and clearing one gives a short breather that heals you.
Enemies hit with too many staggers in a row break free, so heavy spam no longer stun-locks them.

## Bodies, beasts and combos
Fighters can be one of four bodies: biped, beast (ears, snout, tail, claws), spirit (a legless floating wisp) or mech
(boxy head, V-fin, armored joints). The forge picks one from the description; "Change body" cycles it.
New enemies: ink hounds (fast four-legged lungers) and wraiths (floating casters you have to jump to reach).
Combos: the 4th J on the ground is a spinning three-hit finisher, and the 4th J in the air is a diving two-hit finisher.
A long combo builds Drive (10+ hits: 8% faster attacks, 25+: 15%). When two players hit the same enemy within a
moment of each other they trigger a LINK strike for bonus damage and ultimate charge.

## Mastery and stats
Your fighter grows on the way up: Initiate, then Adept (zone 2: light attacks crackle with energy), Master
(zone 4: heavies and slams send energy waves across the ground and crack it) and Grandmaster (the Warden:
bigger, two-way waves, energy slashes on lights, a glowing aura). Each rank also adds half a point to all four
stats. In the forge you can shift the 12 stat points between Health, Power, Speed and Defense (1 to 5 each).

## Scoreboard and hall of victories
Type your name in the forge. Hold Tab for the live scoreboard; reaching the summit shows a victory board with
each player's name, fighter, damage, KOs, best combo, parries and downs (MVP starred). Every summit is saved to
the Hall of victories (artifact `db`, collection `victories`, plus a localStorage copy).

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
