# Game Design — DEAD MEMORY

> **Core premise:** The player escapes a deteriorating digital world by deleting objects, capabilities, systems and ultimately making decisions about what can survive.

**Current public build:** V5.2, *The Living Corruption*. [Play here](https://dead-memory-64k.tejasdrive07.chatgpt.site/).

## Design pillars

1. **Subtraction, not accumulation.** Reclaim scarce memory by deleting something that changes play.
2. **Consequences are playable.** A sacrifice should create new routes, obstacles, or trade-offs rather than only affect dialogue.
3. **The past can help the present.** Recorded echoes retain the capabilities and companion they had when captured.
4. **Discover, then understand.** Introduce mechanics interactively, support independent puzzle solving, and offer progressive hints.
5. **The conclusion is a decision.** The final memory problem should reflect the player's previous sacrifices.

## World and story

The player wakes inside a corrupted simulation with a 64 KB memory budget. **Pip**, a small companion, helps the player discover the world. Memory gates, broken systems, recordings and an advancing purge gradually reveal the stakes.

The game's central question: **If you cannot save everything, what deserves to survive?**

Narrative and endings are intentionally not fully explained here to preserve the first playthrough.

## The deletion loop

1. Find a route or a memory-gated obstruction.
2. Examine objects and available game rules.
3. Choose what to remove or preserve.
4. Reclaim memory, but inherit a new physical constraint.
5. Adapt with movement, mechanical puzzles, echoes and alternate paths.
6. Continue toward the next memory gate.

### Examples

| Deletion | Benefit | Gameplay consequence |
|---|---|---|
| Wall | Clears a passage and recovers memory | Changes the traversable geometry |
| Gravity | Opens aerial routes | Requires new positioning and descent |
| Jump | Recovers memory | Ground-based navigation changes |
| Sentry AI | Alters enemy behaviour | A hostile entity can become useful |
| Interface | Frees memory | Information disappears, and hidden paths may become apparent |
| Pip / second jump | Satisfies an early memory requirement | Future traversal uses a different set of available aids |

Actual outcomes depend on the player's route and game mode.

## Paradox echoes

A recorded self replays earlier movement. Its recorded capabilities can differ from those retained by the present-day player. This permits puzzles that depend on **something you have already deleted**, without simply undoing the sacrifice.

## Living Corruption (V5.2)

- **Rooks:** Flying enemies that move, telegraph attacks and can interact with the game's deletion system.
- **The Purge:** A visible, advancing threat that makes traversal time-sensitive.
- **Fragile environments:** Hazardous surfaces and reactive scenery that make the city feel unstable.
- **Trade-offs:** The player can encounter a substantial resource cost to stop the chase, with lasting narrative consequences.

## Modes

**Story** centres atmosphere, exploration and learning, while including a significant pursuit.

**Corrupted** applies more aggressive memory pressure, additional pursuits, harsher obstacles and more threatening enemies.

**Zero Loss** changes the fundamental first sacrifice: preserve both Pip and the second jump by sacrificing colour, and pursue a secret route.

## Accessibility and clarity goals

- Teach movement and first deletion before intense threats.
- Signal hazards before contact; avoid unannounced punishment.
- Keep the game solvable with sound disabled.
- Provide hints and a clear method to retry.
- Keep essential help usable even after deleting the visible interface.
- Support keyboard and on-screen controls.

## What makes it distinct

The most important moment is **not merely deleting something**. It is discovering that a past recording still remembers and carries what the player gave up. The mechanics turn a resource decision into a personal consequence.

## Scope

This document describes the **publicly playable game's design**; it is not a substitute for source-code documentation. Confirm exact engine architecture and dependencies from the original V5.2 source export before documenting build commands.
