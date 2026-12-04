# Game design

Food Fight! is a kitchen-themed hero collector and automated squad battler. The player recruits heroes, develops a brigade, selects a head chef, arranges the lineup and spends battle rewards on recruitment and upgrades.

## Setup and combat

A new game starts with Chef Blaze, 300 spatulas, 15 recipe books and five deployed heroes: Bouncer Buster, Barnaby Breadstick, Baguette Benoît, Tia Tomato and Sudsy Sergio. Slots 1–2 are the front row and 3–5 the back. Reposition exchanges allies before battle. Chefs lead from outside the five hero slots.

Initiative advances an active-time counter toward 1,000. A ready hero acts and spends 1,000 initiative points. Stun can consume a turn. The turn strip projects upcoming actions from current initiative. Taunts and each signature ability determine targets. Damage, healing, shields, burn and stun feed the combat log, counters and report. Base direct damage subtracts 35% of target DEF, applies the course multiplier, rounds, and floors at 12 before shields absorb it. Use the skill implementation for exceptions and additional effects.

A defending Appetizer takes 70% damage from an Entrée, an Entrée from a Dessert, and a Dessert from an Appetizer. Other matchups use 100%. On the player's side, three, four or five matching courses give the following brigade-wide opening bonuses.

| Course | Stat | 3 heroes | 4 heroes | 5 heroes |
|---|---|---:|---:|---:|
| Appetizer | Initiative | 12% | 18% | 25% |
| Entrée | HP | 15% | 22% | 30% |
| Dessert | ATK | 15% | 22% | 30% |

A lineup containing all three courses earns Balanced Menu (+10% HP, ATK and DEF) when a matching-course tier has not already triggered. Chef ultimates use a separate energy meter with a threshold of 100. Auto Chef starts enabled; players can switch to manual and use the ready button. Battle speed supports 1× and 2×.

## Recruitment and growth

A 100-spatula lunchbox contains three independently rolled cards. Each draw chooses a rarity and then a hero from that pool. A new hero unlocks immediately; duplicates award that hero's shards.

| Rarity | Draw chance | Duplicate shards |
|---|---:|---:|
| Common | 34% | 5 |
| Uncommon | 26% | 6 |
| Rare | 18% | 8 |
| Epic | 12% | 10 |
| Legendary | 7% | 12 |
| Mythic | 3% | 15 |

Heroes start at level 1 and one star. A shard unlock costs 10. Each star upgrade costs 10 × current stars, up to five stars. Level-up cost is 3 + 2 × (current level − 1) recipe books. HP, ATK and DEF scale by (1 + 0.18 × extra stars) × (1 + 0.06 × extra levels) × encounter scale. Base initiative gains 4% per extra star. The game rounds derived stats before battle.

Wins pay the stage's listed spatulas plus 4 + stage ID recipe books. Losses pay a rounded quarter of the spatulas and one book. Victory advances the selected stage if another stage exists. Daily quests track two wins, two player chef ultimates and one lunchbox, with separate claimable rewards. The date key uses the local calendar day.

## Stages

| Stage | Rival chef ID | Scale | Win spatulas | Enemy formation, front to back (IDs) |
|---|---|---:|---:|---|
| Stage 1: Al Pastor Afterburn | blaze | 0.92 | 90 | buster, pete, bob, tia, celery |
| Stage 2: Simit Oven Scramble | sugar | 1.05 | 115 | pretzel, waffle, pippa, mimi, sunny |
| Stage 3: Sushi Counter Showdown | wasabi | 1.15 | 135 | pete, avocado, taco, olivia, boba |
| Stage 4: Carolina Pit Clash | smokey | 1.28 | 160 | lobster, ribeye, spuddy, pepper, theo |
| Stage 5: Sunday Ragù Rumble | nonna | 1.44 | 195 | ribeye, gordy, charlie, gina, espresso |
| Stage 6: The Final Service | antoine | 1.65 | 250 | wagyu, lobster, caviar, dragonfruit, saffron |
