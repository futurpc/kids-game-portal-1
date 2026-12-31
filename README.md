# Kids Game Portal

A collection of 16 browser games for young kids (around age 5): 11 fun games and 5 educational games, connected by a play-pass system so learning earns play. Big tap targets, full screen, works on iPad, Mac and phone. No ads. Progress, stars and tickets are saved per player name profile, with optional cloud sync and a parent dashboard.

**Play it live: https://goshas-games.vercel.app/**

<p align="center"><img src="screenshots/super-pip.svg" alt="Super Pip Adventure" width="560"></p>

## How learning unlocks fun — the play-pass dependency

The educational games and the fun games depend on each other through one currency: 🎟️ **play passes**.

- **Educational games are always free** to play, any level, any time.
- Finishing the **next uncompleted (frontier) educational level** earns **+3 play passes**. Replaying completed levels is practice for stars and earns **0 passes**, clearly labeled "Practice · no tickets". Once every level of a game is done, the top level keeps earning +3.
- **Fun games cost passes to start:** playing an already-unlocked fun level costs **1 pass**.
- A brand-new fun level has two dependencies: the previous level in that game must be passed, **and** unlocking + playing it costs **2 passes**. After that, replays cost 1.
- At 0 passes, tapping a fun game gently sends the child to an educational game to earn more.
- Restarting after losing inside a level is always free — passes only pay for starting.

So a child who wants more Mario-style adventure first practices math, letters, logic, coding or water-flow puzzles, earns passes, and spends them on fun levels. One educational round (+3) pays for, say, unlocking a new level (2) plus one replay (1).

Educational games are built to resist brute-force tapping: answers stay locked until the child counts the pictures, wrong answers reshuffle and require looking again, and question screens show only the question and big answer choices in the center — nothing misleading around them.

## Games

### Fun games (cost play passes)

| Game | Levels | What it is |
|------|--------|------------|
| Super Pip Adventure | 38 | Mario-style platformer: world tour (Moscow, Tel Aviv, Jerusalem, Ashkelon, Paris, Tokyo, Sarasota, Miami…), underground, underwater reef, volcano, then a sky trilogy — pilot drones (35), fly a rocket through asteroids (36), low-gravity Moon base (37), New Year Ice Cave (38); mushroom bonuses in every level |
| Turbo Dash | 5 | Sonic-style speed platformer with loops, rings and spin dash |
| Powder Ride 3D | 5 | 3D downhill skiing/snowboarding through gates |
| Cube Builder | 13 | Minecraft-style mine-and-build voxel game: Jungle Temple, Ocean Monument (swim/dive), Ember Fortress, Void Islands, Diamond Mountain, Ded Moroz Village, Snegurochka Ice Palace, New Year Night |
| Maze Muncher | 5 | Pac-Man-style classic mazes, online 2-player rooms with QR/link join |
| Snake | 5 | Classic snake with growing levels |
| Brick Breaker | 5 | Paddle-and-ball brick breaking |
| Memory Match | 5 | Flip cards and match picture pairs |
| Chess Pals | 5 | Friendly chess vs Robo, grown-up same-screen, or two screens online (QR/link/animal code) |
| Checkers Pals | 5 | Friendly checkers, same modes as Chess Pals |
| Digger Classic | 8 | Classic 1983-style digging: emeralds, money bags, Nobbins/Hobbins, cherry bonus, original level layouts |

### Educational games (free, earn +3 passes per level)

| Game | Levels | What it teaches |
|------|--------|-----------------|
| Web Hero Math | 5 | Addition and subtraction to 10, count-the-pictures first |
| ABC Letters | 5 | English letter sounds, upper/lowercase, first letters |
| Logic Lab | 5 | Odd one out, patterns, sorting, bigger/smaller, mini mazes — no sound needed |
| Little Coder | 10 | Visual coding: arrow programs that drive a robot to the star, longer paths, gems, repeat loops, two robots, robot maze |
| Water Works | 10 | Rotate pipes to guide the water stream to its target, two-target puzzles later |

## Screenshots

<table>
<tr>
<td align="center"><img src="screenshots/super-pip.svg" alt="Super Pip Adventure" width="260"><br>Super Pip Adventure</td>
<td align="center"><img src="screenshots/turbo-dash.svg" alt="Turbo Dash" width="260"><br>Turbo Dash</td>
<td align="center"><img src="screenshots/powder-ride.svg" alt="Powder Ride 3D" width="260"><br>Powder Ride 3D</td>
</tr>
<tr>
<td align="center"><img src="screenshots/cube-builder.svg" alt="Cube Builder" width="260"><br>Cube Builder</td>
<td align="center"><img src="screenshots/maze-muncher.svg" alt="Maze Muncher" width="260"><br>Maze Muncher</td>
<td align="center"><img src="screenshots/underwater-reef.svg" alt="Underwater Reef level" width="260"><br>Underwater Reef (Super Pip 29)</td>
</tr>
<tr>
<td align="center"><img src="screenshots/web-hero-math.svg" alt="Web Hero Math" width="260"><br>Web Hero Math</td>
<td align="center"><img src="screenshots/logic-lab.svg" alt="Logic Lab" width="260"><br>Logic Lab</td>
<td align="center"><img src="screenshots/water-works.svg" alt="Water Works" width="260"><br>Water Works</td>
</tr>
<tr>
<td align="center"><img src="screenshots/abc-letters.svg" alt="ABC Letters" width="180"><br>ABC Letters</td>
<td align="center"><img src="screenshots/chess-pals.svg" alt="Chess Pals" width="260"><br>Chess Pals</td>
<td align="center"><img src="screenshots/checkers-pals.svg" alt="Checkers Pals" width="260"><br>Checkers Pals</td>
</tr>
<tr>
<td align="center"><img src="screenshots/drone-sky-ride.svg" alt="Drone Sky Ride level" width="260"><br>Drone Sky Ride (Super Pip 35)</td>
<td align="center"><img src="screenshots/rocket-launch.svg" alt="Rocket Launch level" width="260"><br>Rocket Launch (Super Pip 36)</td>
<td align="center"><img src="screenshots/moon-landing-2.svg" alt="Moon Landing 2 level" width="260"><br>Moon Landing 2 (Super Pip 37)</td>
</tr>
</table>

## Players, stats and parent dashboard

First open asks "Who's playing?" — each name profile keeps its own stars, unlocked levels and pass balance, with an optional 4-digit PIN. The 📊 parent dashboard shows per-game opens, play time, learning-vs-fun balance, sortable by time/opens/finished/stars/tickets/last played, and an Admin view across all synced players (Admin tab only for the Gosha profile with PIN). Sound is off by default. Profiles sync through Supabase when configured; everything also works offline from local storage.

## Tech

Plain HTML, CSS and JavaScript, no build step. The app code lives in `code/` as `*-part*.txt` chunks (the single-file app is ~6.6 MB, split so it can be pushed and deployed in pieces); `index.html` fetches the chunks, joins them and runs. Serve the folder from any static host and open `index.html`. Installable as a full-screen web app. Online Maze Muncher rooms use PeerJS. Screenshot mode: `?shot=1&game=maze&level=1` renders a level directly.
