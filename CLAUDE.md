# Circle Shooter

A retro arcade-style browser game. Single self-contained HTML file, no dependencies.

## How to Run

Open `circle-shooter.html` directly in any browser — no server needed.

## Gameplay

- **Goal**: Destroy circles approaching from all directions before they reach you
- **Controls**: Move mouse to aim, **left-click** or **Space** to shoot
- **Lives**: 3 lives; brief invincibility after each hit
- **Waves**: Difficulty escalates every N kills — faster circles, more spawns per interval

## File Structure

```
circle-shooter.html   ← entire game (HTML + CSS + JS, ~350 lines)
```

### Code Layout (inside circle-shooter.html)

| Section | Description |
|---|---|
| `<style>` | Canvas centering, CRT scanline overlay, Google Font import |
| `player` object | Tracks angle to cursor, handles shoot cooldown, draws turret |
| `Projectile` class | Velocity-based movement, out-of-bounds culling |
| `Enemy` class | 3 size tiers (small/medium/large), neon colors, HP pips |
| `Particle` class | Burst on enemy death, fade by lifetime |
| `spawn` object | Interval-based spawner; interval shrinks each wave |
| `checkCollisions()` | Circle-circle distance checks (projectile↔enemy, enemy↔player) |
| HUD / screens | Score, wave, lives hearts; start/game-over screens with blink |
| `loop()` | `requestAnimationFrame` game loop with delta-time |

## Enemies

| Size | Radius | HP | Points |
|---|---|---|---|
| Small | 8–12 | 1 | 10 |
| Medium | 16–22 | 2 | 15 |
| Large | 28–38 | 3 | 30 |

## Persistence

High score stored in `localStorage` under key `cs_hi`.

## Aesthetic

- Black background with a star field and CSS scanline overlay
- Neon palette: cyan player, magenta/yellow/orange/green circles, white projectiles
- **Press Start 2P** font (Google Fonts CDN) — requires internet for first load
- Glow effects via canvas `shadowBlur`
