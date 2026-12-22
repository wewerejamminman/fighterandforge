# Fighter and Forge (Inkstorm)

An online co-op (2–4 players; up to 4 recommended, the game does not turn a fifth away) stick figure brawler that runs in the browser as a single `index.html`.
Describe an original fighter, Claude turns them into a stick figure with a weapon, element and three
special moves on a shared power budget, and the party fights waves of ink enemies up a mountain. At the summit
you can upgrade a move, climb again, or duel each other.

## How to install
There is nothing to install to play online.

1. **Play with friends (recommended).** Open the live Inkstorm artifact on claude.ai:
   https://claude.ai/artifact/87RN3ZrbEYS7S1qBYdt9hZ. The owner invites friends from the artifact's **Share**
   menu. Everyone needs a claude.ai account and the same version of the game, and friends join the same room automatically when they open the page.
   After an update, the owner moves the shared version forward in Share so everyone is on the same build.
2. **Desktop app (optional).** Claude can install an artifact as a Mac, Windows or Linux app. Use the install
   option on the artifact page if you want Inkstorm in its own window.
3. **Run it locally (solo).** Clone this repo and open `index.html` in a browser, or serve the folder:
   ```
   git clone https://github.com/wewerejamminman/fighterandforge.git
   cd fighterandforge
   python3 -m http.server 8000   # then open http://localhost:8000
   ```
   Outside claude.ai there is no multiplayer room, no Claude forge and no shared library or suggestion box:
   you get solo mode, the built-in Quick forge, and saves on this device only.

## How to play
1. **Forge a fighter.** Type your name (for the scoreboard), a fighter name and a short description, then press
   **Forge with Claude** (or **Quick forge**). Tune the 12 stat points with + and −, reroll the look, or change
   the body (biped, beast, spirit, mech). You can also pick any fighter from the shared library.
2. **Pick your loadout.** Every fighter carries a melee weapon and a ranged weapon; change either with the
   **Melee** and **Ranged** buttons.
   - Melee: fists, sword, katana, greatsword, dualblades, daggers, spear, staff, hammer, scythe, axe.
   - Ranged: gun, bow, kunai, bolt. You have 6 shots; they refill over time and faster when your blade hits.
3. **Enter the arena.** A short opening scene plays (any key skips it). Head right up the mountain.
4. **Fight through seven zones.** Each zone opens with a title card, locks you in, and throws ink at you.
5. **Grow as you go.** Clearing zones raises your mastery rank and stats, and unlocks energy strikes and waves.
6. **Reach the summit** and make camp (see below).

### Controls
Keyboard; gamepads work too (shoot is the left stick click).

| Key | Action |
| --- | --- |
| A / D | move |
| W or Space | jump (double jump, hold for height) |
| S | drop through platforms / fast fall |
| J (or Z) | light slash, ground and air |
| K (or X) | heavy; branches a J string; in the air: spike |
| H or R | shoot (hold to charge) |
| L (or C) | launcher (hold to rise with the enemy) |
| S+J / S+K in the air | dive kick / ground slam |
| Shift | dash (J during dash: dash strike) |
| U I O (or 1 2 3) | your three abilities |
| E or ; | parry (time it to the swing) |
| P or Q | ultimate when the meter is full |
| F | take or leave the mounted gun |
| Tab | hold for the scoreboard |
| Enter or click | at the summit, open the camp |
| M | mute or unmute all sound (not while typing) |
| Esc | menu; at the camp, ready for the next climb |

### Combos
The same list is in the pause menu.

| Input | Move |
| --- | --- |
| J J J J | Whirlwind (in the air: Falling Star) |
| J K | Rising Cut: launches, and you can jump out of it |
| J J K | Cross Cut: breaks guard |
| J J J K | Flash Draw: dash through, the cuts land a beat later |
| K K | Earthsplitter |
| Air J K | Crown Breaker |
| Air J J K | Wheel Cut |
| H H H | Triple Tap |
| Hold H | Piercing Shot (3 ammo) |
| J then H | Point Blank; press J again to carry the string on |
| H hits at range, then J | Blade Rush (J pressed while the shot is still flying waits for it) |
| L or Rising Cut, then H in the air | Air Volley |

Alternating blade and shot builds a SWITCH bonus. Stand next to a downed friend to revive them. Mix up moves,
stay airborne and parry to charge your ultimate. Hitting the same enemy as a friend at nearly the same moment
triggers a LINK strike.

## Joining mid-run
Friends can open the page at any point: during a fight, the Ink Tide, the Warden, the camp or a duel. They pick a
fighter, press **Enter the arena** and drop into the party's climb where it is (during a duel they watch until it
ends). Joining does not reset anything. Whoever is already hosting keeps hosting; if that player leaves, another
player who is already in carries on from the same zone, enemies and checkpoint. In the Ink Tide a late joiner
appears on a safe ledge near the lowest climber still standing.

Hiding the tab hands hosting to another active player at once, and coming back picks up the party's current
world. A player who is paused, hidden, unresponsive or still in the camp panel is not waited for on the Ink Tide,
does not set off ambushes and is not counted in a wipe; in the Ink Tide they come back on a safe ledge. If you are
alone in the game, pausing stops everything.

## Music and sound
The score is synthesised in the browser and follows the game: menu, travel, fight (it builds with more enemies,
longer combos and low health), the Ink Tide, the Warden, the Master's finishing strike, victory and duels. It starts
on your first click or key press and fades out while the page is hidden.
- **M** mutes or unmutes all sound.
- The **Music** button at the top of the forge screen turns only the music on or off.
- The pause menu (Esc) has separate **Music volume** and **Effects volume** sliders.

These settings are saved on your device.

## Summit camp
The victory board shows everyone's stats and the climb is saved to the Hall of victories. About 8 seconds later
(or on Enter or click) the summit camp opens:
- **Choose an upgrade.** One per climb, for one of your three abilities or your ultimate, up to level 5. Upgrades
  stack for the rest of the run and are cleared when you change fighter. Each card shows the exact next effect:
  extra shots, damage and piercing for projectiles; radius and damage for bursts; distance and damage for dashes;
  length and damage for beams; duration for buffs; all of them get shorter cooldowns; the ultimate hits harder and
  charges faster. Your saved fighter is not changed.
- **Leave a suggestion** (see below).
- **What next?** **Next climb**, or **Duel your friends** (needs at least one friend in the game).

The next climb starts when every player has chosen, or 90 seconds after the summit. While the camp is open you
can't be hurt and don't trigger ambushes, so nobody is pulled into a fight mid-sentence. Typing in the box takes
back your "ready".

## Duels
If at least two players choose duel once everyone has chosen, everyone in the game fights free for all on the
summit. A 3-2-1 countdown, full health, empty ultimate, no revives. Dash, parry (which staggers the attacker),
shield and defense all work, and taking too many hits in a row breaks you free. Last one standing wins; after
90 seconds the highest share of health wins. Leaving counts as being out. Then you are back at camp to rematch or
climb on. Duels don't count toward the climb's victory record.

## The climb
One level on repeat for now: push right through seven mountain zones. Each ambush locks the arena until it's clear,
zone 4 is a machine gun nest you can take over (F) to hold off the next wave, the last zone holds the Warden, and the summit flag leads to the camp, from where the next climb brings tougher enemies. A wipe returns everyone to
the last checkpoint.

The sun sinks as you climb: it starts high in a pale sky and ends as a huge red sun behind a gate at the Warden,
just before sunset, with light rays, drifting leaves and swaying grass.

Seven zones now: after the gun nest and the wide arena comes the Ink Tide, a vertical climb up stacked ledges while
ink rises from below (anyone it catches is lost; everyone left must reach the top ledge). The Warden crashes down
with a name card, and when he is nearly beaten the kung fu master from the opening forms from the fighters' spirit and
delivers the final blow. Each zone opens with a title card, and clearing one gives a short breather that heals you.
Enemies hit with too many staggers in a row break free, so heavy spam no longer stun-locks them.

## Bodies, beasts and Drive
Fighters can be one of four bodies: biped, beast (ears, snout, tail, claws), spirit (a legless floating wisp) or mech
(boxy head, head crest, armored joints). The forge picks one from the description; "Change body" cycles it.
New enemies: ink hounds (fast four-legged lungers) and wraiths (floating casters you have to jump to reach).
A long combo builds Drive (10+ hits: 8% faster attacks, 25+: 15%). When two players hit the same enemy within a
moment of each other they trigger a LINK strike for bonus damage and ultimate charge.

## Mastery and stats
Your fighter grows on the way up: Initiate, then Adept (zone 2: light attacks crackle with energy), Master
(zone 4: heavies and slams send energy waves across the ground and crack it) and Grandmaster (the Warden:
bigger, two-way waves, energy slashes on lights, a glowing aura). Each rank also adds half a point to all four
stats. In the forge you can shift the 12 stat points between Health, Power, Speed and Defense (1 to 5 each).

## Suggestion box
Write an idea at the summit camp, or any time with **Suggest something** on the forge screen. Suggestions are saved
to the artifact's shared database (collection `suggestions`) where the maker and Claude can read them, and shown in
the Suggestion box section of the forge screen.

Some players (guests from outside the owner's organization) can read the shared database but not write to it. Their
suggestions, victories and new fighters wait in an outbox on their device and are passed through the live room to a
player who can write, usually the owner. The message says "Saved. It'll be
delivered next time the owner's here" while it waits, "Passed on. Waiting for confirmation" once another player
says they have it, and "Sent. Thank you!" only when it shows up in the shared database (if the database can't be
read, it stays on "Passed on"). Delivery needs both people to have the page open at the same
time. Another player's "got it" is not taken as proof: the entry stays in the outbox until it shows up in the shared
database, and is offered again on a later visit if it never does (where the database can't be read, it is dropped
after 5 such visits). A fighter that has already been delivered is not overwritten by later edits from such a guest.
A player who writes for others passes on at most 5 entries per guest and 20 in all per visit, one every 5 seconds,
dates them within the last 90 days and marks them `relayed`.

## Scoreboard and hall of victories
Type your name in the forge. Hold Tab for the live scoreboard; reaching the summit shows a victory board with
each player's name, fighter, damage, KOs, best combo, parries and downs (MVP starred). Every summit is saved to
the Hall of victories (artifact `db`, collection `victories`, plus a localStorage copy).

## Story and library
The climb opens on a short scene: a kung fu master leaves his wife to do his duty, and the players' fighters take
shape from his spirit. Every forged fighter is saved to a shared library (artifact `db`, collection `fighters`,
plus a localStorage copy) and can be picked to play again. Changing the body, look or weapons of a fighter
someone else made saves your own copy and leaves theirs alone. Opening the page never replaces a newer library entry.

## How it works
- Rendering: canvas 2D, procedural stick figure poses, hit-stop, screen shake, weapon trails.
- Multiplayer: the artifact `room` capability, presence only. One player hosts enemies, waves and
  phases and keeps that role while they are in the game (on departure the lowest-id player already in takes over);
  other players send their hits through presence and simulate their own fighter. In a duel
  the attacker reports what connected and the victim decides what it does to their own health.
- Character forge: the artifact `sample` capability asks Claude for a JSON spec; `normSpec` clamps it to the
  power budget. A keyword-based forge is the fallback.
