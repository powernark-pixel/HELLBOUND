# HELLBOUND ideas

Game ideas that aren't built yet. One short entry each: what it is and a few notes on how it could work.
Nothing here is a plan or a promise. When an idea gets built, delete its entry.

## Biome-specific crafting loot (Path of Exile style)

Monsters in certain biomes drop certain kinds of crafting loot, so where you farm decides what you can craft.

- **Each biome has its own crafting materials.** For example, a flooded crypt drops reroll-type materials, a foundry drops upgrade materials, a flesh pit drops corruption materials. Each one does one clear job, like PoE currency orbs (reroll affixes, add an affix, raise rarity, corrupt).
- **Drop weighting.** A biome's own materials are common there, other biomes' materials are rare there but not impossible. A rare "signature" material only drops in one biome, mostly off its elites or boss.
- **Farming pull.** Players pick which area to run based on what they want to craft, which gives every biome a reason to be revisited. Trials or modifiers on a level could raise its material drop rate.
- **Fits what's there.** Rides on the existing drop roll in `js/combat.js` and the loot and affix data in `js/data.js`; biomes would just add a material table per level.
- **Variant: slot machine jackpot.** Instead of (or as well as) biome materials, hitting a jackpot on the slot machine lets you add a stat to an item. Biome materials could be the steady, targeted way to craft and the jackpot the lucky big hit, or the jackpot could be the only way to add a stat at all.
- **Open questions.** Where crafting happens (the blood altar?), whether materials stack in their own stash tab, and whether blood sigils can buy them.

## Rogue wanderers

Every now and then a rogue wanderer turns up: a random fighter like the player, with their own gear and build, and you have to fight them.

- **A fight against your own kind.** Built from the same parts as the player (a random set of items and affixes, the same moves, stamina and staggers), so it plays like a duel rather than another monster.
- **Rare and random.** A small chance per level or floor to appear, maybe announced so the player knows something is hunting them.
- **Worth it.** Drops some of their gear, so beating one is a shot at a full rare or better item.
- **Open questions.** Do they hunt you down or wander until they spot you? Can they fight the monsters too?

## Inspiration: Quasimorph

Dave thinks Quasimorph is good inspiration for HELLBOUND. Which parts to borrow is still open; likely candidates are its tense, high-stakes runs where you can lose what you carry, and its loot and gear depth.
