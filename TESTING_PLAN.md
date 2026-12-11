# Testing Plan: CUPFLAP

**Author:** Garrett Fryer  
**Project:** CUPFLAP  
**Status:** Planned tests for the first playable prototype

## 1. Overview

This document outlines how I will test CUPFLAP, a cartoon flying adventure and shooter inspired by Flappy Bird and Cuphead. The plan covers player movement, obstacle avoidance, combat, health, and XP progression. Each user story includes acceptance criteria, test procedures, expected results, and opportunities for automated testing.

The boundary tests build on [Boundary Test Data](Boundary-Test-Data.md). For the first prototype, the proposed vertical movement range is 0 to 600 pixels, maximum health is 3 HP, and the first level increase requires 100 XP. These values can be adjusted as development progresses. All tests are planned, not yet executed.

## 2. User Stories and Acceptance Criteria

### User Story 1: Player Movement

As a player, I want to control Flap while flying through obstacles so that I can safely navigate each level.

#### Acceptance Criterion 1: Responsive flight controls

**Requirement(s):** R1. The flap control must move the player upward, and gravity must pull the player downward when no input is given.

**Purpose:** Ensure the player has reliable control over Flap.

**Test Case US1.1**

- **a) Feature:** Flight controls and gravity.
- **b) Test:** Start a test level at vertical position 300. Press the flap control once, advance the game simulation, and observe the player's movement. Release the control and allow gravity to act until the player begins falling. Repeat using the desktop keyboard and phone touch control.
- **c) Expected Result / Behavior:** Flap moves upward after the input and eventually falls when no additional input is given. Both input methods trigger the same flight behavior.
- **d) Automation Candidate:** Yes. Rule-based tests can check changes in position and velocity. Input responsiveness and control feel should also be tested manually.

#### Acceptance Criterion 2: Obstacle avoidance and collision

**Requirement(s):** R2. Flap must be able to fly through valid openings, but contact with a damaging obstacle must reduce health.

**Purpose:** Prevent false collisions and make obstacles function correctly.

**Test Case US1.2**

- **a) Feature:** Pipe openings and obstacle collision.
- **b) Test:** Start with 3 HP. Fly through the center of a pipe opening without touching either pipe. Reset the test and fly directly into a pipe.
- **c) Expected Result / Behavior:** Passing through the opening does not reduce health. A single damaging collision reduces health from 3 HP to 2 HP.
- **d) Automation Candidate:** Yes. Rule-based collision tests can check overlapping and nonoverlapping hitboxes. Visual hitbox alignment should also be checked manually.

### User Story 2: Combat and Survival

As a player, I want to attack enemies and survive boss fights so that I can advance through the Inkwell Isles.

#### Acceptance Criterion 1: Attacking enemies and bosses

**Requirement(s):** R3. Ink pellets must damage enemies on contact. Melee attacks must only damage bosses within the allowed attack range.

**Purpose:** Ensure combat works without allowing unintended damage.

**Test Case US2.1**

- **a) Feature:** Shooting and boss melee attacks.
- **b) Test:** Spawn an enemy with 2 HP and fire two test pellets that each deal 1 damage. Repeat with a pellet that misses. Then attempt a melee attack against a regular enemy, a boss outside melee range, and a boss inside melee range.
- **c) Expected Result / Behavior:** Two successful pellet hits defeat the enemy. A missed pellet deals no damage. Melee attacks damage only the boss within range. A defeated enemy is removed once.
- **d) Automation Candidate:** Yes. Rule-based tests can check damage, enemy type, attack range, and defeat events.

#### Acceptance Criterion 2: Damage and death

**Requirement(s):** R4. Player health must stay between 0 and 3 HP. At 0 HP, gameplay must stop and the retry screen must appear once.

**Purpose:** Make sure death is detected correctly and the player can retry.

**Test Case US2.2**

- **a) Feature:** Health system and retry screen.
- **b) Test:** Start with 3 HP. Apply three separate 1 HP damage events. Attempt another damage event after death, then select Retry.
- **c) Expected Result / Behavior:** Health changes from 3 to 2 to 1 to 0. At 0 HP, the game stops active gameplay and shows the retry screen once. Further damage has no effect. Retry starts a fresh attempt with 3 HP.
- **d) Automation Candidate:** Yes. Repetitive tests can check the damage, death, and retry cycle. The retry screen should also be checked visually.

### User Story 3: XP and Progression

As a player, I want to earn XP and improve my abilities so that I feel rewarded for completing challenges.

#### Acceptance Criterion 1: Earning rewards

**Requirement(s):** R5. Defeating enemies and completing objectives must award the configured XP reward exactly once and update the XP display.

**Purpose:** Prevent missing or duplicated rewards.

**Test Case US3.1**

- **a) Feature:** XP rewards and HUD.
- **b) Test:** Start at level 1 with 20 XP. Defeat a test enemy worth 10 XP. Complete a test objective worth 20 XP. Attempt to trigger each completed reward event again.
- **c) Expected Result / Behavior:** XP increases from 20 to 30 to 50. The XP bar displays 50% of the first level threshold. Duplicate reward events do not increase XP.
- **d) Automation Candidate:** Yes. Rule-based tests can compare expected and actual XP and check duplicate events.

#### Acceptance Criterion 2: Level increases and upgrades

**Requirement(s):** R6. The first level increase must occur at 100 XP. Extra XP must carry over, and the associated upgrade must be granted once.

**Purpose:** Ensure progression is fair and earned XP is not lost.

**Test Case US3.2**

- **a) Feature:** Level progression and ability upgrades.
- **b) Test:** Set the player to level 1 with 95 XP. Award 20 XP and record the resulting level, remaining XP, and upgrade count. Advance several additional frames without awarding more XP.
- **c) Expected Result / Behavior:** The player reaches level 2 with 15 XP remaining. The level 2 upgrade is granted exactly once, and no further level increase occurs without sufficient XP.
- **d) Automation Candidate:** Yes. Rule-based tests can verify threshold calculations, carried XP, and upgrade events.

## 3. Boundary and Edge Testing

For these tests, reset the relevant game state before each input. The values represent one unit below, exactly at, and one unit above each boundary.

### Boundary / Edge 1: Vertical Movement

**Requirement(s):** R1. Flap's vertical position must remain within the playable range of 0 to 600 pixels.

**Purpose:** Prevent Flap from leaving the playable area during flight or falling.

#### Test Case BE1.1: Upper numerical boundary

- **a) Upper Boundary:** 600 pixels (bottom of the playable area).
- **b) Testing data used:** 599, 600, 601.
- **c) Expected Result / Behavior:** Apply each value as a proposed vertical position and run the boundary check.

| Proposed Y position | Expected Y position | Expected behavior |
| --- | --- | --- |
| 599 | 599 | Valid position. |
| 600 | 600 | Exact boundary is allowed. |
| 601 | 600 | Position is clamped; downward motion beyond the boundary stops. |

- **d) Automation Candidate:** Yes. Rule-based tests can verify the resulting position.

#### Test Case BE1.2: Lower numerical boundary

- **a) Lower Boundary:** 0 pixels (top of the playable area).
- **b) Testing data used:** -1, 0, 1.
- **c) Expected Result / Behavior:** Apply each value as a proposed vertical position and run the boundary check.

| Proposed Y position | Expected Y position | Expected behavior |
| --- | --- | --- |
| -1 | 0 | Position is clamped; upward motion beyond the boundary stops. |
| 0 | 0 | Exact boundary is allowed. |
| 1 | 1 | Valid position. |

- **d) Automation Candidate:** Yes. Rule-based tests can verify that the player never leaves the playable area.

### Boundary / Edge 2: Player Health

**Requirement(s):** R4. Health must remain between 0 and 3 HP, and death must trigger once when health reaches 0.

**Purpose:** Prevent negative health, excess health, and failed death events.

#### Test Case BE2.1: Upper boundary

- **a) Upper Boundary:** 3 HP.
- **b) Testing data used:** 2, 3, 4.
- **c) Expected Result / Behavior:** Apply each proposed health value to a living player through the health update logic.

| Proposed HP | Expected HP | Expected behavior |
| --- | --- | --- |
| 2 | 2 | Valid health value. |
| 3 | 3 | Maximum health is allowed. |
| 4 | 3 | Health is limited to the maximum. |

- **d) Automation Candidate:** Yes. Rule-based tests can verify health limits.

#### Test Case BE2.2: Lower boundary

- **a) Lower Boundary:** 0 HP.
- **b) Testing data used:** -1, 0, 1.
- **c) Expected Result / Behavior:** Begin with a living player and apply each proposed health value independently.

| Proposed HP | Expected HP | Expected behavior |
| --- | --- | --- |
| -1 | 0 | Health is clamped to 0 and death triggers once. |
| 0 | 0 | Death triggers once and the retry screen appears. |
| 1 | 1 | Player remains alive. |

- **d) Automation Candidate:** Yes. Rule-based tests can verify health and the correct death state.

### Boundary / Edge 3: XP Progression

**Requirement(s):** R5 and R6. XP cannot be negative, and the first level increase occurs when XP reaches or exceeds 100.

**Purpose:** Prevent incorrect level increases, negative XP, and lost rewards.

#### Test Case BE3.1: Upper threshold

- **a) Upper Boundary:** 100 XP, the first level threshold rather than a permanent XP cap.
- **b) Testing data used:** 99, 100, 101.
- **c) Expected Result / Behavior:** Start at level 1 with 0 XP for each test and award the specified amount.

| XP awarded | Expected level | Remaining XP | Expected behavior |
| --- | --- | --- | --- |
| 99 | 1 | 99 | No upgrade is granted. |
| 100 | 2 | 0 | Level increases and one upgrade is granted. |
| 101 | 2 | 1 | Level increases, one upgrade is granted, and excess XP carries over. |

- **d) Automation Candidate:** Yes. Rule-based tests can check XP calculations and upgrade events.

#### Test Case BE3.2: Lower boundary

- **a) Lower Boundary:** 0 XP.
- **b) Testing data used:** -1, 0, 1.
- **c) Expected Result / Behavior:** Start at level 1 with 0 XP and submit each value as an XP reward.

| XP reward | Expected XP | Expected behavior |
| --- | --- | --- |
| -1 | 0 | Invalid negative reward is rejected. |
| 0 | 0 | No progress or level increase occurs. |
| 1 | 1 | XP increases normally. |

- **d) Automation Candidate:** Yes. Rule-based tests can verify input validation and reward calculations.

## 4. Automated Test List

Automated tests will check game logic using controlled inputs and compare actual values with expected values. Rule-based tests check fixed game rules, repetitive tests repeat actions to catch recurring problems, and high-volume tests use many generated inputs to find unexpected failures.

| Test ID | Automated test | Recommended type | Reason |
| --- | --- | --- | --- |
| US1.1 | Flight controls and gravity | Rule-based | Position and velocity follow defined rules. |
| US1.2 | Obstacle collision | Rule-based | Hitbox contact determines whether damage occurs. |
| US2.1 | Shooting and boss melee | Rule-based | Damage and attack eligibility have predictable outcomes. |
| US2.2 | Damage, death, and retry | Repetitive | Repeating the full cycle helps find state reset errors. |
| US3.1 | XP rewards | Rule-based | Each completed event must award the correct XP once. |
| US3.2 | Level progression and upgrades | Rule-based | The threshold and carryover can be calculated exactly. |
| BE1.1 | Maximum Y position | Rule-based | Position must not exceed 600. |
| BE1.2 | Minimum Y position | Rule-based | Position must not fall below 0. |
| BE2.1 | Maximum health | Rule-based | Health must not exceed 3 HP. |
| BE2.2 | Minimum health and death | Rule-based | Health must not fall below 0 and death must trigger once. |
| BE3.1 | XP level threshold | Rule-based | Level and remaining XP must match the threshold rules. |
| BE3.2 | Minimum XP reward | Rule-based | Invalid negative rewards must be rejected. |
| AUTO1 | Generated movement and health values | High-volume | Test thousands of values to catch unexpected boundary failures. |
| AUTO2 | Repeated enemy defeats and XP awards | High-volume | Simulate many reward events with a fixed random seed to detect lost or duplicated rewards. |

### Manual Testing

I will manually test the responsiveness of controls, the difficulty of pipe openings, boss attack fairness, animations, and the readability of the health and XP displays on desktop and phone. These features require human judgment even when their underlying logic can be automated.

### Test Execution and Reporting

I will run the tests once the related features are implemented, record the actual result and mark each test as Pass or Fail. Failed tests will be recorded with the test data, steps to reproduce the issue, and expected behavior. After fixing a bug, I will rerun the failed test and related tests to make sure the fix did not break another feature.
