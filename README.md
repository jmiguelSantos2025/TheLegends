# I Am Legend — Information Systems Fundamentals

![OpenCode](https://img.shields.io/badge/opencode-%23000000.svg?style=for-the-badge&logo=opencode&logoColor=ffffff) 
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)

A 2D pixel-art survival game (320x180) inspired by the book *I Am Legend* by Richard Matheson.
One continuous run of ~7.5 minutes: explore during the day, gather resources, kill sleeping vampires, reinforce the house at dusk, and survive the night siege until dawn.

Built with Excalibur and Vite, using TypeScript.

This is an **open-source** project licensed under the **MIT License**. See [LICENSE](LICENSE).

## Requirements

- [Node.js](https://nodejs.org/) 20+ (includes npm)
- A modern browser with Canvas and Web Audio support

## Tech Stack

- [TypeScript](https://www.typescriptlang.org/)
- [Excalibur.js](https://excaliburjs.com/) (game engine)
- [Vite](https://vite.dev/) (dev server and build)
- Procedural pixel art (Canvas) and procedural sound effects (Web Audio)

## Run

```bash
npm install
npm run dev      # opens at http://localhost:5173
```

## Tips

- At night, barricade the safe house's two doors and two windows before the vampires arrive.
- Sleeping vampires take 1.5x damage: kill them during the day to reduce the siege.
- The pistol is loud and wakes nearby monsters; the bat is silent and deals area damage.
- Wood comes from crates and drops; keep at least 2 for the doors.
- Hunger drops over time; when it reaches zero, health drains. Eat (F) before you starve.
- Giant vampires are slower, but they have a lot of health and hit hard at the end of the night.

## Controls

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Move | WASD / arrows | Left stick |
| Attack | Space / J | A |
| Interact / barricade | E | X |
| Switch weapon | Q / Tab / 1-2-3 | B |
| Use bandage | H | Y |
| Eat | F | — |
| Toggle sound | M | — |
| Start / restart | Enter | Start |

## Objective

- **Day (2 min):** explore, collect ammo/bandages/food/wood, kill sleeping vampires.
- **Dusk (30 s):** warning; return home and barricade doors/windows with wood (E).
- **Night (4 min 30 s):** awakened vampires attack in waves; survive.
- **Dawn (30 s):** the threat fades until the cycle ends.
- **Victory:** reach dawn. **Defeat:** health reaches zero.

## Structure

```
src/
  audio/       SFX and music; change for sounds
  components/  Health, Hunger, StateMachine, etc.; change for reusable entity rules
  core/        EventBus, GameClock, ThreatDirector, A*, lighting, utilities; change for core mechanics
  data/        config, items, weapons, enemies, difficulty, map, dialogue; change for balancing/content
  debug/       F1 overlay; change for diagnostics
  entities/    Player, Enemy, Pickup, Projectile, Barricade, Npc; change for actor behavior
  graphics/    procedural sprites and tiles; change for visuals
  scenes/      GameScene; change for match flow/orchestration
  systems/     combat, collision, loot, line of sight, interaction, dialogue; change for pure rules
  ui/          HUD, overlays, dialogue, lighting; change for interface
public/        static files (music)
```

All art is procedural; sound effects use Web Audio and the background music is in `public/music/terror.mp3`.
Audio is unlocked on the first click or key press; `M` toggles sound.

## Free Assets and Pending Items

The game does not depend on external art or sound packs: sprites and sound effects are generated
in code. For future replacements, use sources with an explicit license and record the chosen
file's license:

| Need | Suggested source | License |
| --- | --- | --- |
| UI, impact, and footstep sounds | [Kenney](https://kenney.nl/assets) | CC0 |
| Ambience, loops, and one-shot effects | [Freesound](https://freesound.org) | CC0 or CC BY (check per file) |
| Sprites, tiles, and items | [OpenGameArt](https://opengameart.org) | Varies (check per file) |
| Current background music | `public/music/terror.mp3` | Confirm before redistributing |

Book items still without their own sprite or effect: **garlic**, **mirror**, and **stake**.

## License

[MIT](LICENSE) © 2026 João Miguel
