# Hellbound

A top-down action roguelike that runs in the browser. Fight your way through procedurally generated floors of hell, collect the souls of the demons you slay, trade them for upgrades, and defeat the boss to escape.

**▶ Play it in your browser:** https://safegrind.github.io/hellbound/

Made by a team of three (Carlos Humbert Jhon, Fanuel Wara and Semen Kovalenko) as the final project for the Game Programming course at John Abbott College (Fall 2026). It's built in plain JavaScript on the course's canvas engine, with no game framework.

![Title screen](docs/screenshots/title.png)

## The game

Inspired by *The Binding of Isaac*, each run is different. Rooms lock when you enter until every enemy is dead; then the doors open and a reward drops. Killed enemies drop souls that fill your soul meter, and every level-up pauses the game to let you pick one of three upgrade cards. Some upgrades only boost stats; others give you new attacks, like saws that orbit around you or fireballs. Survive the traps, clear the floors and beat the boss to win.

![Gameplay](docs/screenshots/gameplay.png)

### Controls

| Key | Action |
|---|---|
| **W A S D** | Move |
| **Arrow keys** | Slash your sword in that direction |
| **Esc** | Pause |
| **I** (title screen) | Instructions |

## What I built

I owned two of the six major features.

**Soul upgrade system.** Enemies drop souls that fill a level meter. The experience curve is 1, 1, 2, 2, 3, 3… so the player gets stronger quickly at first but can't snowball out of control before the boss. Each level-up opens a card screen with three random picks: every card has a 24% chance to be a rare *ability* card and otherwise rolls a stat card (Attack Up, Defense Up, Speed Up or Health Up). Hovering a card lifts it and shows its description. The ability cards add new ways to fight:
- **Saw**: blades orbit the player using tweens, spacing themselves evenly as you stack more.
- **Fireball**: a projectile attack whose radius grows as it's upgraded.
- **Demonic Arm**: turns the sword black and makes it 33% bigger.

![Upgrade cards](docs/screenshots/upgrade-cards.png)

**Boss fight.** The final floor ends with a multi-phase boss. It's invulnerable most of the time and can only be damaged when it slams its hands down, so the fight is about reading its attacks and punishing the opening instead of rushing it. It breathes fireballs, slams its hands, and below 50% health switches to a second phase that adds laser attacks (one aimed at the player, or two at once). Beating it wins the run.

## What the team built

- **Carlos**: player movement and sword combat (directional slashes, knockback, hit tracking per swing), room locking and doors, and the procedural floor generator. Floors grow from the start room in a random "favourite direction" so their shapes vary, and the furthest room becomes the boss room.
- **Fanuel**: the enemy roster and hazards. Chasers use **A\* pathfinding** to get around pillars and avoid hazards, Shooters fire at the player, and Chargers wind up, dash and get stunned when they hit a wall. Hazards are spike traps, lava and fire jets.

## How it's built

- **State machines** run both the game (title, play, upgrade, pause, game over, victory) and individual entities (player, Charger, boss).
- **Inheritance**: `Entity` → `Player`, `Enemy`; `Enemy` → `Chaser`, `Shooter`, `Charger`, `Boss`; `Hazard` → `SpikeTrap`, `LavaTile`, `FireJet`.
- **Data over classes**: upgrades, pickups and projectiles are configured as data instead of one class each.
- **Juice**: screen shake, hit flashes, knockback and particles.
- **Quality checks**: JSDoc types everywhere, checked on every push by a GitHub Actions workflow (Biome + TypeScript CheckJS).

## Run it locally

The game uses ES modules, so it needs a local web server:

```bash
npx serve .
# or: python -m http.server
```

Then open the printed address. There's no build step.

## Credits

- Course engine (`lib/`) provided by the Game Programming course at John Abbott College.
