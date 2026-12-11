# Boundary Test Data

**Game:** CUPFLAP  
**Name:** Garrett Fryer

The following tests cover movement, player health, and XP progression. The numbers below are proposed values for the first playable prototype and can be adjusted later.

## Logic Point A: Player Movement

Flap must stay within the playable area while flying, avoiding pipes, and dashing around obstacles. For testing, the valid vertical position of the player's hitbox is 0 to 600 pixels, with 0 at the top.

| Boundary Input | Why It's a Boundary | Test Data | Expected Outcome | What Could Break |
| --- | --- | --- | --- | --- |
| Minimum vertical position | The player reaches the top of the playable area. | `y = 0`; player presses flap. | Flap stays at the upper boundary and cannot fly above it. | The player could disappear offscreen. |
| Maximum vertical position | The player reaches the bottom of the playable area. | `y = 600`; gravity pulls Flap downward. | Flap stays within the bottom boundary. | The player could fall out of the level. |
| Position outside the playable area | A fast movement update attempts to pass a screen boundary. | `y = 5`; movement attempts to set `y = -20`. | The game sets `y = 0` and stops movement beyond the boundary. | Flap could escape the level or avoid obstacles unfairly. |

## Logic Point B: Player Health

Flap loses health when hit by enemies or obstacles. For testing, the player starts with a maximum of 3 HP.

| Boundary Input | Why It's a Boundary | Test Data | Expected Outcome | What Could Break |
| --- | --- | --- | --- | --- |
| Zero health | The player has reached the minimum amount of health. | `HP = 1`; enemy deals 1 damage. | HP becomes 0, gameplay stops, and the retry screen appears. | The player could continue playing after dying. |
| Maximum health | The player cannot have more than the maximum allowed health. | `HP = 3`; a new level attempts to restore health to 3. | HP remains at 3. | Health could exceed the maximum if restoration is added instead of set. |
| Negative health | Incoming damage exceeds the player's remaining health. | `HP = 1`; boss deals 2 damage. | HP is set to 0 and the death event triggers once. | Health could become negative or the game could fail to detect death. |

## Logic Point C: XP and Level Progression

Flap earns XP by defeating enemies and completing objectives. For testing, the first level increase requires 100 XP. XP earned beyond the threshold carries over to the next level.

| Boundary Input | Why It's a Boundary | Test Data | Expected Outcome | What Could Break |
| --- | --- | --- | --- | --- |
| Zero XP | The player begins with no progress toward the next level. | `Level = 1`, `XP = 0`. | The XP bar displays 0% and no level increase occurs. | The player could receive an upgrade before earning XP. |
| XP reaches the level threshold | The player earns exactly enough XP to advance. | `Level = 1`, `XP = 99`; enemy awards 1 XP. | The player advances to level 2 and the XP counter resets to 0. | The level increase might not trigger at exactly 100 XP. |
| XP exceeds the level threshold | The player earns more XP than needed to advance. | `Level = 1`, `XP = 95`; boss awards 20 XP. | The player advances to level 2 and keeps the remaining 15 XP. | Extra XP could be lost or the player could receive the same upgrade multiple times. |

## Quick Reflection

**Which logic point feels most fragile?**  
Player movement feels the most fragile because CUPFLAP relies on precise movement and obstacle avoidance. A small mistake could allow players to escape the playable area.

**What will I need to watch out for when coding this?**  
I need to check boundaries after every movement update, keep health within its allowed range, and make sure death and level increases only happen once per event.

**Which boundary case surprised me?**  
The XP overflow case surprised me because reaching the next level should not cause the player to lose any extra XP they earned.

## Debugging Plan

During the first playable prototype, I will use temporary debug controls to set the player's position, health, and XP to the values in these tables. I will trigger each event and compare the actual results with the expected outcomes. I will fix any unexpected behavior and repeat the tests before adding more levels or bosses.
