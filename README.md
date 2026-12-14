# base-unit-veteran-promotion

Promotion after a win: the winner of a battle may gain the `Veteran` improvement. A library: nothing registers on
import.

## API

Deep-import the modules; there is no index.

- `lib/veteranPromotionRules`:
  - `veteranPromotionRules({ ruleRegistry, unitImprovementRegistry, randomNumberGenerator }, { strengthScale, id?,
    Improvement?, canPromote?, strengths? }): Defeated[]`, one `Defeated` rule. When a unit wins a battle (`action` is
    one side's attack on the other), it is granted `Improvement` (a `Promotion`: `Veteran` by default) with the chance below,
    through core-unit-promotion's `grantPromotion(winner, Improvement, 'battle')`, and `Promoted` is processed. A
    `GrantPromotion` rule can answer with another promotion, experience or nothing; `Promoted` is processed only when
    a promotion was granted.
  - Left alone, with no number drawn: a destroyed winner, one that already has `Improvement` (`hasPromotion`), and one
    `canPromote` refuses (by default, a unit with the `SingleUse` trait). A chance of 0 or 1 draws nothing either. Only
    `Improvement` counts as already promoted: a `GrantPromotion` rule that grants another class in its place is
    responsible for not granting it twice.
  - The chance is the first `PromotionChance` answer that isn't `undefined`; with none, `strengthChance` (below). The
    strengths are `strengths(attacker, defender, action)`,
    by default `attackStrengths`: core-unit's `strength`, the attack times `min(1, moves)`, as base-unit-action-attack
    fights. A game that fights with base-combat-rounds passes its `roundsStrengths(ruleRegistry)` instead, so the
    chance also sees what `CombatModifiers` rules change.
  - The rule has `High` priority, so it reads the strengths before a game's own `Defeated` rules destroy the loser and
    take its improvements. A game whose destroying rule is `High` too registers this one first.
- `lib/Rules`:
  - `PromotionChance(winner, loser, action) → number`, for a game to set the chance (1 always promotes).
  - `Promoted(unit, loser, action)`, for a notice to the unit's player.

## The chance

OpenCiv2 (github.com/richardpenman/civ2, read at 49f26ec, `unit_resolve_attack_veterans`) promotes when
`rand % (A + D) <= loser`, over whole-number strengths at 8 steps to 1. `strengthChance(attack, defence, attackerWon,
strengthScale)` is that chance: the strengths times `strengthScale`, truncated, then `(loser + 1) / (A + D)`, and
always when `A + D` is 1 or less. At a scale of 8, 1 against 1 is 9 in 16, and 3 beating 1 is 9 in 32: the weaker the
loser, the less a win teaches. A game that wants another chance answers `PromotionChance`.
