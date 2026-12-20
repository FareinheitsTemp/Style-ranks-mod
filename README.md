[English](README.md) | [Українська](README.uk.md)

# Fareinheits Style Ranks (v0.3.1 — Beta)

**Combat Ranks for Prince of Persia: Warrior Within** is a beta modification (`v0.3.1`) that introduces a *Devil May Cry*-inspired dynamic Style Rank system (`D` → `SSS`) for **Prince of Persia: Warrior Within** (OpenJade / Jade Studio).

> Status: **Beta 0.3.1** (early release; player taunt / provocation is temporarily disabled in this build).
> Status: Added ability to lock on any enemy and cancel locking in.

---

## Mod File

- `Fareinheits Style Ranks.jtmod` — compiled **Jade Studio** mod package (`.jtmod`) for `prince.bf` (Prince of Persia: Warrior Within / OpenJade). Apply it using Jade Studio or a compatible `.jtmod` mod manager (e.g., PoP Mod Manager / Jade Studio).

---

## Controls

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Open **Style Records** menu (chapter stats) | `H` | `R3` |
| Close **Style Records** menu | `ESC` or `H` | Pause or `R3` |

*(Available in any gameplay room outside dialogs, cutscenes, and the main menu.)*

---

## How It Works

### 1. Style Ranks (`D` — `SSS`)
During combat, a HUD meter appears on the right side of the screen showing your current rank, progress bar, active fight score, hit counter (`HITS`), and live combat events (`ACROBATIC!`, `FINISHER!`, `SAND POWER!`, `CLEAVE!`, `KILL BONUS!`, `REPEAT...`, `DAMAGED!`).

| Rank | HUD Label | Style Points | Score Multiplier | **Overdrive** Bonus |
| --- | --- | --- | --- | --- |
| **D** | `DEADLY` | 1 – 99 | `1x` | — |
| **C** | `CARNAGE` | 100 – 199 | `2x` | — |
| **B** | `BRUTAL` | 200 – 299 | `3x` | — |
| **A** | `ATOMIC` | 300 – 399 | `4x` | Prince voice quotes on rank-up |
| **S** | `SMOKIN'` | 400 – 499 | `5x` | **+25%** damage, **1.08x** speed |
| **SS** | `SMOKIN' STYLE!!` | 500 – 599 | `6x` | **+45%** damage, **1.16x** speed |
| **SSS** | `SMOKIN' SICK STYLE!!!` | 600 – 700 | `8x` | **+75%** damage, **1.24x** speed |

*Note: **Overdrive** speed (`1.08x` / `1.16x` / `1.24x`) applies when world time scale is normal (`1.0`). Reaching rank `A` or higher triggers Prince combat voice quotes (4s cooldown).*

---

### 2. Scoring & Combo Variety
The mod tracks your last **4 attacks/animations**:
- **New move** (not in the last 4): maximum gain (`+34` at D–B, `+26` at A, `+20` at S–SSS).
- **Back-to-back repeat (`REPEAT...`)**: heavy spam penalty — `+4` pts on the first repeat at D–B, `0` afterwards or at higher ranks.
- **Recent move (within last 2–4 moves)**: reduced gain (`+6` to `+22` depending on recency and rank).
- **Multi-enemy cleave (`CLEAVE!`)**: hitting multiple enemies in the same swing (`< 0.28s` apart) awards `+26` base pts without a repeat penalty.

**Additional Base Point Bonuses:**
- **Sand Power (`SAND POWER!`)**: `+22` — landing hits while Slow-Mo or Fast-Forward is active.
- **Acrobatic (`ACROBATIC!`)**: `+16` — aerial, wall, or elevated strikes above the target.
- **Finisher (`FINISHER!`)**: `+20` — heavy and finishing blows.
- **Combo Flow**: `+14` — every 5th non-spam hit in a combo.
- **Kill Bonus (`KILL BONUS!`)**: `+45` style pts and `+rank × 100` score on kill.
- **Blocked / Parried hits**: `+5` style pts and `+10` score, refreshing the grace timer.

---

### 3. Rank Decay & Damage Penalties
- **Smooth Decay**: after a short grace window without hits (`1.95s` at D–C, `1.55s` at B–A, `1.15s` at S–SSS), style points drain continuously — faster at higher ranks (`16/s` at D up to `78/s` at SSS).
- **Taking Damage (`DAMAGED!`)**: `-240` style points, resets hit counter (`HITS`), and deducts **25%** of your active fight score.
- **Death**: resets active fight score, rank, style points, and move history.

---

### 4. Chapter Tracking & Persistence (`Style Records`)
The mod automatically tracks your performance across **3 story chapters** and persists records inside game saves (`.SAV`):
1. **Prince Way** — Prince section before becoming the Sand Wraith.
2. **Sand Wraith** — Sand Wraith chapter.
3. **Finale** — final chapter after returning to the Prince.
4. **Overall Average** — combined average score and rank across tracked chapters.

After completing each chapter (once cutscenes/videos finish), an 8-second completion banner displays your average rank and score. You can open **Style Records** anytime in-game with `H` / `R3`.
