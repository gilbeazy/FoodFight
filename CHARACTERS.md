# Characters and asset decisions

Playable baseline 1.00.015 contains 30 heroes and six head chefs. All have embedded card portraits and Kitchen figures. Use stable IDs when connecting art, saves, voice clips and combat behavior. The ability text below is transcribed from the playable roster. The resolution code in `executeCombatStep` and `applyChefUltimate` determines actual combat results.

## Hero roster

| ID | Hero | Rarity | Role / course | Signature ability and roster description |
|---|---|---|---|---|
| `buster` | Bouncer Buster | Common | Front of House / Entree | **Stockpot Lid Slam** — Bashes an enemy for 130% ATK and grants himself a +95 HP Pot-Lid Shield. |
| `barnaby` | Barnaby Breadstick | Common | Front of House / Appetizer | **Crusty Taunt** — Taunts enemies to attack him and boosts his own Defense by +30%. |
| `pete` | Pickle Pete | Common | Front of House / Appetizer | **Brine Jar Bash** — Slams a dill pickle jar for 125% ATK and grants himself a +105 HP Brine Shield. |
| `tia` | Tia Tomato | Common | Line Cook / Appetizer | **Heirloom Snipe** — Launches a cherry tomato at the lowest-HP Back Row enemy for 145% ATK. |
| `celery` | Crunchy Celery | Common | Dish & Prep / Appetizer | **Crisp Snap** — Restores 125% ATK HP to your lowest ally and boosts their Initiative +10. |
| `spuddy` | Spuddy Sam | Common | Line Cook / Entree | **Mashed Potato Mortar** — Lobs a steaming scoop for 145% ATK and slows target Initiative by -15. |
| `sunny` | Sunny-Side Sid | Common | Line Cook / Entree | **Skillet Sizzle** — Flips a scorching egg for 140% ATK and inflicts Burn for 2 turns. |
| `pretzel` | Pretzel Paul | Common | Front of House / Dessert | **Salted Knot Guard** — Taunts foes for 1 turn and gains a +110 HP Twisted Crust Shield. |
| `bob` | Baguette Benoît | Uncommon | Line Cook / Appetizer | **Crust-Breaker Thrust** — Strikes for 155% ATK, dealing 210% massive bonus damage against shielded targets! |
| `sam` | Sudsy Sergio | Uncommon | Dish & Prep / Appetizer | **Power Rinse** — Cleanses Burns and restores 145% ATK as HP to your most injured ally. |
| `ned` | Nephew Naoki | Uncommon | Line Cook / Entree | **Scalding Broth Whip** — Snipes a Back Row foe for 140% ATK and inflicts spicy Burn for 2 turns. |
| `mimi` | Mimi Mixer | Uncommon | Dish & Prep / Dessert | **Turbo Whip Boost** — Supercharges your strongest ally with +30% ATK and +15 Initiative. |
| `olivia` | Olive Olivia | Uncommon | Dish & Prep / Appetizer | **Extra-Virgin Drizzle** — Restores 85% ATK HP to your 2 lowest allies and boosts their Defense +20%. |
| `taco` | Taco Tony | Uncommon | Line Cook / Entree | **Salsa Verde Splash** — Splashes the enemy Front Row for 112% ATK and lowers their Defense -15%. |
| `waffle` | Waffle Wally | Uncommon | Front of House / Dessert | **Maple Grid Wall** — Slams a golden waffle shield for 125% ATK and grants himself +125 HP Shield. |
| `gordy` | Gordy Gorgonzola | Rare | Front of House / Dessert | **Aged Aroma** — Slams a wheel of blue cheese into an enemy, reducing their ATK by 25%. |
| `pippa` | Pippa Pie | Rare | Line Cook / Dessert | **Whipped Cream Volley** — Hurls cherry cream pies across the entire enemy Back Row for 115% ATK. |
| `theo` | Truffle Theo | Rare | Dish & Prep / Entree | **Black Truffle Infusion** — Restores 135% ATK HP to the most injured ally and grants them +25% ATK. |
| `boba` | Boba Bella | Rare | Line Cook / Dessert | **Tapioca Rapid-Fire** — Fires pearl boba at a Back Row foe for 155% ATK and slows their Initiative -15. |
| `avocado` | Avo-Guard Mateo | Rare | Front of House / Appetizer | **Guac Fortress** — Grants your Front Row allies a +115 HP Guac Shield and Taunts foes. |
| `espresso` | Espresso Elena | Rare | Dish & Prep / Dessert | **Double-Shot Overdrive** — Boosts your entire squad’s Initiative +15 and ATK +18%, plus heals lowest ally. |
| `ribeye` | Sir Ribeye | Epic | Front of House / Entree | **Sizzling T-Bone Cleave** — Cleaves the entire enemy Front Row for 122% ATK and heals 30% of damage dealt. |
| `pepper` | Chefette Pepper | Epic | Line Cook / Entree | **Habanero Flamethrower** — Torches the enemy Front Row for 122% ATK and sets them ablaze for 2 turns. |
| `gina` | Gelato Gina | Epic | Dish & Prep / Dessert | **Triple-Scoop Brainfreeze** — Freezes a Back Row enemy (Stun 1 turn) for 130% ATK and heals your team 45% ATK. |
| `lobster` | Lord Lobster | Epic | Front of House / Appetizer | **Claw Crushing Snap** — Crushes a foe for 160% ATK, shattering shields and gaining +130 HP Shell Shield. |
| `charlie` | Churro Charlie | Legendary | Line Cook / Dessert | **Cinnamon Sugar Flurry** — Unleashes a 165% ATK duel strike and permanently boosts his own Initiative. |
| `wagyu` | Wagyu Baron | Legendary | Front of House / Entree | **A5 Marbled Bastion** — Slams the enemy Front Row for 130% ATK, Taunts foes, and gains a +150 HP Shield. |
| `saffron` | Saffron Empress | Legendary | Dish & Prep / Appetizer | **Golden Paella Radiance** — Cleanses all allies, restores 75% ATK HP to the entire squad, and boosts ATK +20%. |
| `caviar` | Tsar Caviar | Mythic | Line Cook / Appetizer | **Beluga Pearl Barrage** — Bombards the enemy Back Row for 135% ATK and reduces their ATK by 25%. |
| `dragonfruit` | Dragonfruit Deshi | Mythic | Line Cook / Dessert | **Pitaya Nova** — Blasts the enemy Front Row for 138% ATK, inflicts Burn, and heals self 30% of damage. |

## Head chefs

| ID | Chef | Archetype | Ultimate and roster description |
|---|---|---|---|
| `blaze` | Chef Blaze | Tempo Snowball | **Fry-Basket Barrage** — Rains crispy fries on all enemies for 16% Max HP damage and lowers their Initiative by 10%. |
| `antoine` | Chef Antoine | Bruiser Sustain | **Silver Cloche Service** — Cleanses Burns & Stuns and restores 35% Max HP to your 2 most injured Heroes. |
| `sugar` | Chef Sabine | Dessert Burst | **Frosting Blitz** — Freezes enemy Front Row in sweet royal icing (Stun for 1 turn) and boosts Dessert ATK +20%. |
| `smokey` | Chef Smokey | Shield-Break & Burn | **Chargrill Inferno** — Shatters enemy Shields, deals 18% Max HP damage to all foes, and inflicts Burn for 2 turns. |
| `wasabi` | Chef Wasabi | Appetizer Rush | **Razor Sashimi Storm** — Slices the 2 lowest-HP foes for 22% Max HP damage and boosts Appetizer ATK +20%. |
| `nonna` | Chef Nonna | Fortress Stall | **Sunday Gravy Blessing** — Wraps your entire brigade in a +150 HP Marinara Shield and boosts squad Defense +25%. |

## Art approval and revisions

| Character | Decision to carry forward | Latest review focus |
|---|---|---|
| Bouncer Buster | Corrected card, Kitchen figure and animation approved after the earlier rework. | Preserve the visible left arm, lid handle behind the shield, and crisp dinner-roll ricochet. Use the corrected gallery reference for future integration. |
| Tia Tomato | Approved winner. Keep the tomato slingshot. | Later motion work corrected the pouch, fork and band overlap and added banner movement. Verify the release reads in the latest loop. |
| Crunchy Celery | Approved winner. | Later motion direction uses the whole stalk snapping, visible fibers and slower faucet water. |
| Spuddy Sam | Approved winner. Preserve steam, butter sparkle and the foil-like shimmer. | Later revision adds stirring mashed potatoes. Keep the character and frame stable. |
| Barnaby Breadstick | Original waiter outfit and forward-facing breadbasket still approved for animation. | Straight, recognizable breadstick; natural hands; bowl-shaped basket braced as a shield with the opening forward. Animate the taunt/flick, basket brace and seasoning falling along the whole stick. Review the loop for distortion and background life. |
| Pickle Pete | Full portrait and animation rework requested. | Explore presenting pickles or a jar. Treat that prop idea as a proposal pending review. |
| Churro Charlie | Cinnamon Flurry preview exists. Final animation approval is unconfirmed. | Follow the cinnamon arc, sparkle and subtle wind movement in the lights. The playable card already has a scoped five-star cinnamon effect. |

The six embedded gallery clips are Buster, Barnaby, Tia, Celery, Spuddy and Charlie. Other entries can preview procedural effects. Keep shipped assets as the baseline for characters without an individual approval note. “Approved winner” records the selected direction; later animation edits still need review where explicit acceptance of that revision is unknown.
