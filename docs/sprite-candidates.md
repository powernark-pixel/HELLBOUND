# Sprite and sound candidates

Third-party art and audio that might fit HELLBOUND. Nothing here is downloaded or in the game yet: these are links and notes
so Dave can look and pick. A scheduled Claude task adds new finds every week (newest batch at the bottom).

## What we're looking for

**Tone (Dave, 29 Nov 2026):** the game reads too goofy right now. Go grimier and darker across sprites, interface and
sound: gritty, worn, blood-stained, Souls-like or Blasphemous-like rather than bright or cute. Interface kits (frames,
bars, buttons, boss bars) are now a wanted category, and the current sounds should be replaced, not just topped up.

From `docs/STYLE_GUIDE.md` and `docs/ideas.md`:

- **Look:** gothic dark fantasy pixel art, light from the top left, 1 px dark outline, 5 to 7 step colour ramps.
  Blood red, gold, fire, bone and ash. Recolouring to the `COL` palette is fine (we did it for Blood FX).
- **Sizes:** monsters 24 to 56 px frames (imp 24, hound/archer/rat 32, demon 40, bosses 56+), item icons 16 × 16
  (32 × 32 drawn at half size works too), effects 16 to 32 px. The world is isometric (32 × 16 diamonds), but
  characters are side-view sheets facing right.
- **Animations:** monster sheets ideally have idle, walk, attack, hurt and death rows.
- **Needs:** more monsters (undead, demons, horrors), crafting-material icons for the biome loot idea, biome tiles
  and props (flooded crypt, foundry, flesh pit), a slot machine and its symbols, spell and hit effects.
- **Licences we can use:** CC0, CC-BY (credit in `CREDITS.md`), or a pack page that clearly allows commercial use.
  Avoid "no derivatives" (we recolour and re-sheet), non-commercial-only, GPL/CC-BY-SA art, and AI-generated packs.
- **Sounds:** dark, gothic, weighty (not cartoony or chiptune). Needs: monster growls, hurt and death cries, spell
  impacts (fire, lightning, blood), loot and crafting, slot machine (reels, lever, jackpot), UI, and ambience or music
  loops per biome (crypt drips, foundry machinery, flesh pit). OGG or WAV; long loops as OGG/MP3. Every sound name the
  game uses is in `audio/README.md`. Kenney's CC0 RPG Audio already covers swings, hits, footsteps and coins.

**Fit** is a quick guess: ★★★ strong, ★★ worth a look, ★ long shot.

## Batch 1 (27 Nov 2026)

### Monsters

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [2D Pixel Art Demon Sprites](https://elthen.itch.io/2d-pixel-art-demon-sprites) | Elthen | $3 | Commercial use allowed (page text) | 32 × 32, fire slash 64 × 32 | Idle, move, attack, damage, death, jump + fire slash effect | ★★★ | A lesser demon; full animation set matches our rows |
| [Mini Daemon](https://opengameart.org/content/mini-daemon) | Timelot | Free | CC0 | 32 × 32 | 9-frame walk in 8 directions | ★★ | Small demon/imp variant; walk only, would need attack and death drawn |
| [Lich, death knight and fallen warrior](https://opengameart.org/content/lich-death-knight-and-fallen-warrior) | Jastiv (Lori Angela Nagel) | Free | CC-BY 3.0/4.0 (credit) | not stated | Skeletal undead with glowing red eyes | ★★ | Crypt elites or a lich mini-boss; comments mention uneven pixel scale |
| [Skeletons Rework](https://opengameart.org/content/skeletons-rework) | AntumDeluge et al. | Free | CC0 | 24 × 32 | 4-direction walk, no attack or death | ★ | Base for a skeleton enemy; needs extra rows |
| [Creatures Asset Pack](https://vnitti.itch.io/creatures) | vnitti | $1.99 (free 5-sprite demo) | Commercial use allowed; demo needs credit | 32 × 32 | 12 horror monsters + 8 variants (zombies, ghosts, wolves, mimic chests); **not animated** | ★★ | Style reference, or mimic chests / ghosts with live-drawn motion |

### Crafting materials and item icons

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Crafting Materials](https://beast-pixels.itch.io/crafting-materials) | Beast Pixels | Free / PWYW | CC0 | ~24 × 24 (unconfirmed) | Gems, ores, ingots, herbs, pelts, potions, with outlines | ★★★ | Biome crafting materials (recolour per biome) |
| [Fantasy RPG Items Icons](https://pixelscapestudio.itch.io/free-fantasy-rpg-items-icons-pixel-art) | PixelScapeStudio | Free | Commercial use, no credit; don't redistribute as-is | 16 × 16 | Potions, rings, scrolls, **orbs**, crystals in 11 colours | ★★★ | PoE-style currency orbs for rerolling / adding affixes |
| [Ore, Ingot, and Gem Icons](https://direpixel.itch.io/ores-ingots-and-gems) | direpixel | $5 | **Not stated** (ask the artist) | 16 × 16 | 48 ores, gems and ingots | ★ | Foundry-biome materials, if the licence checks out |

### Biome tiles and props (isometric)

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Dungeon Isometric Assets](https://philtacular.itch.io/pixel-art-tileset-isometric-dungeon-pack) | philtacular | $7.49 | Commercial use allowed (full licence on a linked page) | 32 px iso grid | Floors, walls, chests incl. a mimic, skulls, cauldrons, chains, banners, torches | ★★★ | Props for crypt and foundry rooms; same grid as ours. No outlines, so props would need ours added |
| [Twilight Dungeons Isometric](https://vitaly-frog.itch.io/twilight-dungeons-isometric-asset-pack) | Night Quest Games | $2 | CC BY-ND 4.0, but page also says you may modify (conflict) | 128 px surface | Floors, walls, gates, candles, sconces, vampire coffins | ★ | Too large for our 32 px tiles, and ND is a risk; look for the coffins and candles only |
| [Castle Crypts Tileset](https://mftinyturtle.itch.io/castle-crypts-tileset) | mftinyturtle | PWYW; commercial licence £3.99 | Non-commercial unless you buy the commercial licence | 16/32/48 | Crypt walls, floors, tombs, statues, animated torch; **top-down, not iso** | ★ | Reference for a crypt palette and tomb shapes |

### Slot machine

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Pixel art slot machine](https://opengameart.org/content/pixel-art-slot-machine) | Vircon32 (Carra) | Free | CC-BY 4.0 (credit) | made for a 640 × 360 screen (same as ours) | Frame, reels, buttons, bonus screens, fruit symbols | ★★ | Slot machine UI; swap fruit for skulls, blood drops and sigils |
| [Pixel Slot Machine](https://cazwolf.itch.io/pixel-slot-machine) | Caz | PWYW | Commercial OK per artist's comment; EULA on linked page | not stated | Machine, lever up/down, cherry, 7, bell, BAR | ★★ | An in-world slot machine prop in the Shack |
| [32x32 Slot Machine](https://kia.itch.io/32x32-slot-machine-pixel-art) | Kia | PWYW | Non-commercial free; commercial = pay what's fair | 32 × 32 | One slot machine sheet | ★ | Small prop, if we pay |

### Spell and hit effects

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Pixel Magic Sprite Effects](https://foozlecc.itch.io/pixel-magic-sprite-effects) | Foozle | Free / PWYW | CC0 | 32 × 32 | 10 animated spells: fireball, molten spear, earth spikes, tornado, portal, explosion | ★★★ | Fire Line upgrades, portal between levels, explosions |
| [Simple Pixel Spell Effects](https://willibab.itch.io/simple-pixel-spell-effects) | Willibab | PWYW | Free for commercial use | not stated | Fire, healing, support, lightning, with Aseprite files | ★★ | Lightning and Blood Flask heal effect |
| [Tiny Spells: Tome of Fire](https://bigwander.itch.io/tiny-spells-tome-of-fire) | BigWander | $5 | Commercial use and edits OK; no redistribution | 32 × 32 canvas, small sprites | Fire bolts with spawn/loop/end rows, diagonal versions | ★★ | Fire projectiles that suit our small scale |

### Looked at and skipped

- [Pixel-MonsterPack-32x32](https://jinosoda.itch.io/monsterpack-32x32) (jinosoda): dark fantasy and the right size, but CC BY-ND (no recolouring) and not animated.
- [Assorted 32x32 creatures](https://opengameart.org/content/assorted-32x32-creatures) (AndHeGames): CC0 but cute and cartoony.

### Sounds

| Pack | Artist | Price | Licence | Format | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Free Monster Voice Pack](https://lazyspar7an.itch.io/free-monster-voice-pack-growls-grunts-death-sounds-wav) | lazyspar7an | Free / PWYW | Commercial use, no credit | WAV | Growls, grunts, pain and death screams, "darker, monster-like" | ★★★ | Imp, hound and demon voices, hurt and death |
| [80 CC0 creature SFX](https://opengameart.org/content/80-cc0-creature-sfx) | rubberduck | Free | CC0 | 80 sounds | Grunts, hurts, monsters, trolls, bugs (some cute) | ★★ | Rats, bugs and filler grunts; pick the darker ones |
| [Free Audio Creature Sample Pack](https://fairlight1337.itch.io/free-audio-creature-sample-pack) | fairlight1337 | Free | Commercial OK, credit required, no redistribution | not stated | Creature growls and voice bits | ★★ | Extra monster voices for variety |
| [Basic Spell Impacts](https://lentikula.itch.io/freecc0-basic-spell-impacts-sfx) | lentikula | Free / PWYW | CC0 | WAV, 20 sounds | Lightning, fire, ice, water impacts | ★★★ | Fire Line hits and lightning |
| [FIRE SPELL SFX pack](https://darkfantasystudio.itch.io/fire-spell-sfx-pack) | Dark Fantasy Studio | €9 | Royalty-free for commercial use; no AI | WAV, 21 sounds | Cinematic fire spells | ★★ | A heavier Fire Line and lava |
| [Slot Machine sounds](https://mixkit.co/free-sound-effects/slot-machine/) | Mixkit | Free | Mixkit Licence (free incl. commercial; check before use) | 12 sounds | Reels spinning, coin wins, payout, bonus | ★★ | The slot machine, pitched down to sound grimmer |
| [Ironchest's Dungeon Music Loops](https://ironchestgames.itch.io/ironchests-dungeon-music-loops) | Ironchest Games | Free / PWYW | CC0; no AI | OGG/WAV, 9 loops | Ambient dungeon music loops | ★★★ | Background ambience per biome (`ambience` in `audio/sfx.js`) |
| [Music Loops Pack 1: Dark Fantasy](https://torone.itch.io/music-loops-pack-1-dark-fantasy) | Torone | Free / PWYW | CC-BY 4.0 (credit) | OGG, 4 loops | Combat, 2 exploration, story | ★★★ | Boss fights (combat loop) and the Shack |
| [Dark chamber](https://opengameart.org/content/dark-chamber) | Marcelo Fernandez | Free | CC-BY 4.0 (credit) | MP3, 1 track | Mysterious, melodic dungeon track | ★★ | The Blood Altar or a crypt biome |

Sounds looked at and skipped:

- [Magic Spell SFX Soundpack](https://thesoundrack.itch.io/freemagicspellsfx) (425 spells incl. dark magic): no licence stated on the page. Worth asking the artist, it's big.
- [80 CC0 creture SFX #2](https://opengameart.org/content/80-cc0-creture-sfx-2) and [Dark Dungeon Ambience](https://opengameart.org/content/dark-dungeon-ambience): no licence shown; check the live page.
- [Medieval Fantasy Inventory Sounds Lite](https://visionaryeight.itch.io/medieval-fantasy-inventory-item-sounds-lite) ($9.99) and [Rummage & Loot](https://justinjetzorbas.itch.io/rummage-loot) ($8): no licence stated.
- Gaps still open: biome ambience beds (dripping crypt, foundry machinery, flesh pit), crafting sounds, and UI.

## Batch 2 (29 Nov 2026): grim direction

Searched for a grimier, darker look and feel, plus interface kits and replacement sounds.

### Grim sprites and tiles

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Dark Enemies Pack](https://williamqm.itch.io/dark-enemies-pack) | WilliamQM | PWYW; $2 to $6 CAD per creature | Commercial OK, don't resell; no AI | 32 to 64 px | Beholder, knight, paragon, behemoth, reaper + spells, all with idle/run/attack/hurt/death | ★★★ | We already use its rat; the rest would make a matching grim roster |
| [Hell Tiles + The Damned](https://gandalfhardcore.itch.io/pixel-art-hell-tiles-enemies-asset-pack-32x32) | GandalfHardcore | $6.99 | Commercial OK; no redistribution | tiles 32 px, enemies 64 px | Hell floors and walls with skulls, spikes, fire; damned souls with walk/attack/death | ★★★ | A hell biome and shambling damned enemies (side-view tiles, so reference or re-cut for iso) |
| [Blood, Gore and More](https://luckythespacecat.itch.io/blood-and-gore-asset-pack) | Luckythespacecat | PWYW | CC-BY 4.0 (credit) | 32 px | Beating heart, lungs, flesh, crimson trees, pentagram, cultist, dark lord | ★★★ | The flesh pit biome, cultist enemies, gore decor |
| [Death sprites](https://myaumya.itch.io/death-sprites) | Myaumya | $1 | Commercial OK, no resale; no AI | 64 × 64 | A reaper with idle, walk, attack, hurt, death | ★★ | A reaper mini-boss |
| [A Dark Dungeon RPG Tileset](https://wrlck.itch.io/a-dark-dungeon-rpg-tileset) | Elisha (wrlck) | $13 | Any project, commercial OK | 16 px (+2×, 3×) | 400+ tiles: punishment chamber with chains, skeletons and blood; caverns | ★★ | Grim props and palette reference for the crypt; top-down, not iso |

### Grim interface kits

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Pixel Art UI: Gothic Dark Fantasy](https://spellsoftpixel.itch.io/pixel-art-ui-gothic-medieval-rpg-dark-fantasy) | SpellSoft Pixel | $7.99 | Commercial OK; no redistribution | two sizes | HP/stamina/mana bars, enemy HP bar, portrait border, buttons; "Dark Souls, Bloodborne vibes" | ★★★ | Replacing our HUD bars and buttons |
| [Gothic Pixel UI](https://abyssowl.itch.io/gothic-pixel-ui) | AbyssOwl | Free demo; paid full | Commercial OK, **credit required**; no AI | 16/24/32 px icons | 272 frames, borders, bars, sliders, toggles in gold, bronze, stone and wood | ★★★ | Menus, inventory and stash frames (try the free demo first) |
| [Dark Ages UI](https://hypnobius.itch.io/dark-ages-ui) | Hypnobius | PWYW | Commercial OK, credit optional; no AI | 32 px | Menu frame autotiles, buttons, scrollbars, stat bar | ★★ | A quick, free test of a darker menu frame |

### Sounds to replace the current ones

| Pack | Artist | Price | Licence | Format | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Gore Sound Effects](https://ad-sounds.itch.io/gore-sound-effects-audio-pack) | AD Sounds | $9.99 | Commercial OK (non-exclusive) | 300+ files | Bones breaking, blood spurts, bites, stabs, crushes | ★★★ | `hit`, `crit`, `kill`, `bigkill`: wet and heavy instead of punchy |
| [Melee Combat Sound Effects](https://ad-sounds.itch.io/melee-combat-sound-effects) | AD Sounds | $9.99 | Commercial OK (non-exclusive) | ~450 files | Swords, axes, spears, metal, swooshes, cinematic hits | ★★★ | `swing`, `hurt`, armour and blocks |
| [DOOM SFX Pack](https://darkfantasystudio.itch.io/doom-sfx-pack) | Dark Fantasy Studio | €9 | Royalty-free for commercial use; no AI | 24 impacts + variants | Sub-bass hits, distorted booms, braams | ★★ | Boss slams, `descend`, the Warden's death |
| [Impact Gore SFX](https://nvthicprod.itch.io/impact-sfx) | Nvthic Sounds | Free / PWYW | Royalty-free, commercial OK | 4 sounds | Meaty gore impacts | ★★ | A free test of a grimmer `hit` |
| [Sonniss GDC 2026 Bundle](https://bedroomproducersblog.com/2026/03/16/sonniss-gdc-2026-bundle/) | Sonniss | Free | Royalty-free, commercial OK | 7.5 GB WAV | Huge mixed library: voices, ambience, foley, glitches | ★★ | Dig for ambience beds and creature voices (needs browsing) |

Batch 2 looked at and skipped:

- [Dark RPG GUI Kit](https://sevenevesai.itch.io/dfgui): AI-assisted graphics (says so on the page).
- [Dark Fantasy Character Pack](https://masuone.itch.io/dark-fantasy-character-pack): no AI statement, and a commenter says it's AI with no denial.
- [Ultimate Dark Fantasy UI](https://finnmercury.itch.io/ultimate-dark-fantasy-ui-v20) ($4.99, Souls-like boss bars, a great look) and [Medieval Gothic UI](https://gabrielatot.itch.io/gothic-medieval-ui): no licence on the page. Worth asking FinnMercury.
- [Blood & Wounds Sounds](https://the-sound-guild.itch.io/blood-wounds-sounds), [DT Sound weapons](https://dt-sound.itch.io/medieval-fantasy-weapons-combat), [DT Sound UI](https://dt-sound.itch.io/medieval-fantasy-ui-sfx), [Cyberwave UI SFX](https://cyberwave-orchestra.itch.io/ultimate-medieval-fantasy-ui-sound-effects): no licence on the page; the UI ones are also clean rather than grim.
- [Dark Dungeon: Pixel Horror Tileset](https://tinypixeldev.itch.io/dark-dungeon-pixel-horror-tileset): says CC0 and "do not redistribute" at once; ask before use.

## Batch 3 (4 Dec 2026)

This week leans on the thinnest categories: the slot machine (no ★★★ yet), biome tiles, biome ambience beds
(foundry and flesh pit), boss music and UI sounds. Every licence below was read on the pack's own page today.

### Monsters

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [UNDEAD Enemy Pack 1](https://fangondev.itch.io/undead-enemy-pack-1) | FangonDev | Ghoul free; full pack $2+ | Commercial OK, modify OK, credit optional; no resale; not for AI | not stated | Ghoul, Cyclops, Undead Mage with idle, walk, spotted, attacks, hurt (not the mage), death | ★★★ | Crypt ghouls and an undead caster; the free ghoul is an easy first test |
| [2D Pixel Art Ghoul Sprites](https://elthen.itch.io/2d-pixel-art-ghoul-sprites) | Elthen | $15 (name-your-price option shown) | Commercial use allowed (page text, full licence on a linked page) | 32 × 32 | Ghoul with idle, move, attack, damage, death | ★★★ | Same artist as the batch 1 demon, so the two would match side by side |

### Biome tiles (isometric)

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [2D Isometric Pixel Art Cave Tiles](https://opengameart.org/content/2d-isometric-pixel-art-cave-tiles) | Kipperfalcon | Free | CC0 (README conflict fixed by the author) | 32, 64 and 128 px | 101 iso cave tiles and 69 props: rocks, minerals, resources | ★★★ | Flooded crypt and foundry rock, plus ore props for crafting-material nodes; check the palette against ours |

### Slot machine and crafting icons

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Gothic Slot](https://yvanzk.itch.io/gothic-slot) | yvanzk | $3.99 | Commercial OK, edits OK, credit optional; no resale; no AI | not stated (cropped PNGs) | Machine body, reels, lever, tombstones, jackpot sign, buttons, arrows, animated coin | ★★★ | The slot machine itself: already gothic, so it needs a recolour rather than a reskin |
| [81 Blood Magic Spells](https://captainskolot.itch.io/81-blood-magic-spells-pixel-art-pack-dark-rituals-hemomancy-icons) | CaptainSkolot | $4.49 (50% off $8.99) | Commercial OK, modify OK, credit optional; no resale; AI not mentioned | 32 × 32 | 81 dark-red spell icons (curses, vampiric rites) | ★★ | Skill and perk icons for blood skills, or flesh pit "corruption" materials; icons only, not animated |

### Sounds

| Pack | Artist | Price | Licence | Format | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [The Factory: Industrial Soundscapes](https://audible-dread.itch.io/the-factory-industrial-soundscapes) | Audible Dread | $8.90 | Commercial OK, credit not needed; no resale | WAV + OGG, 20 tracks | Abandoned-factory soundscapes, tagged horror and ambient | ★★★ | The foundry biome's ambience bed (loop points not stated, check) |
| [Horror Ambiences](https://cyberleaf.itch.io/horror-ambiences) | Cyberleaf Studio | $9 | "Unrestricted" commercial or non-commercial use (included licence) | WAV + OGG, 30 loops (52 min) | 15 seamless horror base loops plus 15 element layers to stack on top | ★★★ | Flesh pit and crypt beds; the layers let one biome vary room to room |
| [Dark Fantasy Music: Boss Battles](https://intersonic-sound.itch.io/dark-fantasy-music-boss-battles) | Intersonic Sound | $20 | Commercial games OK, credit not needed; can't sell the music on its own | WAV, 88 files | 10 tracks, 41 adaptive loops, stingers, percussion loops, 30 voice files | ★★★ | Boss music for the Warden and the Oculus, with stingers for phase changes |
| [6 Dark Fantasy Boss Battle Tracks](https://alkakrab.itch.io/6-dark-fantasy-boss-battle-tracks) | alkakrab | Free | "Absolutely free for commercial use" (page text, no named licence) | MP3/OGG/WAV, 6 tracks + loops | Dark boss battle tracks with separate loop files | ★★ | A free first try at boss music before buying the Intersonic pack |
| [UI Activation SFX Pack](https://darkfantasystudio.itch.io/ui-activation-sfx-pack) | Dark Fantasy Studio | €9 | Royalty-free, commercial OK; no AI | WAV, 48 sounds (+ reversed) | Menu, button, transition and confirm sounds | ★★ | `ui`, `hover`, `equip` and `node`; same studio as batch 1's fire and batch 2's DOOM packs |

Batch 3 looked at and skipped:

- [Pixel Skeleton Asset pack](https://monopixelart.itch.io/skeletons-pack): commercial OK, but the page says not to modify it while the artist's comment says you may. Ask first.
- [Isometric Workstations](https://madburlito.itch.io/isometric-workstations) (forge, alchemy and butchering tables): page discloses AI-assisted code and generated textures.
- [Isometric Tiles: Lava Grounds](https://isotileuniverse.itch.io/isometrictiles-lavagrounds-set-01): no licence on the page (and 64 × 128 tiles).
- [Casino Sound Effects 2](https://gravity-sound.itch.io/casino-sound-effects-2) ($19.99, reels and jackpots) and [Casino Slots Complete Game Audio Pack](https://jamesthecomposer.itch.io/casino-slots-complete-game-audio-pack) ($5): no licence on the page. The second is cheap and has reel spin/stop and jackpots; worth asking the author.
- [Organic Fleshy Interface SFX](https://stormwave-audio.itch.io/organic-fleshy-interface-sfx-pack) and [Game Crafting SFX](https://stormwave-audio.itch.io/game-crafting-sfx-pack): "royalty-free" with the terms only in a PDF. The fleshy UI sounds are a great flesh pit fit if the PDF checks out.
- [Anvils & Hammers SFX](https://blackmid.itch.io/anvils-hammers-sfx), [Dark Dungeon Soundscapes 2](https://rawambience.itch.io/dark-dungeon-soundscapes-2), [Underground Atmospheres](https://ogsoundfx.itch.io/underground-atmospheres), [ARPG Dungeon Music: Crypt](https://intersonic-sound.itch.io/arpg-dungeon-music-crypt), [Horror Ambience Pack](https://alexmorganwest.itch.io/horror-ambience-pack): no licence on the page (Rawambience's has crypt drips and catacomb echoes, a strong fit if confirmed).
- [Caves and Dungeons](https://sonusnovum.itch.io/caves-and-dungeons): "free to use however you wish" but no stated licence or format.
- [5 Free Dark Ambiences](https://ly-filmmusic.itch.io/5-free-dark-ambiences-for-your-game): non-commercial only.
- Gaps still open: slot machine sounds (reels, lever, jackpot) with a clear licence, crafting sounds, a dripping-crypt bed with a confirmed licence, and animated lightning and blood spell effects.

## Batch 4 (11 Dec 2026)

This week aims at the gaps batch 3 left open: animated lightning and blood spell effects, crafting sounds, crypt and
foundry ambience beds with a clear licence, and darker monster voices. Every licence below was read on the pack's own
page today.

### Spell and hit effects

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Magic VFX Pack 1](https://thundersnowpixel.itch.io/magic-vfx-pack-1) | ThundersnowPixel | PWYW ($3 suggested; 2 effects free) | Commercial OK, modify OK, credit optional; no redistribution; not for AI training; no AI used | 64 to 96 px frames | 9 animated effects incl. Thunderbolt (lightning), Black Hole (dark), Fireball, Impact, with Aseprite files | ★★★ | Lightning strikes, a dark void spell, and a generic hit flash; frame sizes are close to ours |
| [Blood Knight VFX](https://frostwindz.itch.io/pixel-art-blood-knight-vfx) | Frostwindz | $6.50 | Commercial OK, modify OK, credit optional; no redistribution; no AI used | 128 to 256 px canvases | 6 animated blood skill effects (7 to 21 frames), PSD + PNG frames | ★★★ | Blood skills and the Blood Altar; the first animated blood spells we've found. Canvases are large, so check the effect size inside |
| [Skill Animations: Lightning](https://frostwindz.itch.io/pixel-art-skill-animations-lightning) | Frostwindz | PWYW | Commercial OK, modify OK, credit optional; no redistribution | 128 to 256 px canvases | 6 lightning effects (4 to 8 frames), PSD + PNG frames | ★★ | Lightning spells and a boss strike; same artist as Blood Knight so they'd match |

### Monsters

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Animated Monsters](https://stealthix.itch.io/animated-monsters) | Stealthix | PWYW | CC0 | not stated (small; 39 kB zip) | Zombie, skeleton, witch with idle, walk, punch, hurt, fall | ★★ | Free crypt filler enemies with the full set of rows; likely needs a darker recolour |

### Sounds

| Pack | Artist | Price | Licence | Format | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Infernal Creature Vocalizations](https://magicsoundeffects.itch.io/infernal-creature-vocalizations) | Magic Sound Effects | $15 | Commercial OK, modify OK, no royalties; no redistribution (one line says "one commercial project", which is fine for us) | WAV + OGG, 224 sounds | Roars, growls, 28 deaths, 24 pains, attack voices for demons and undead | ★★★ | Demon and imp voices, hurt and death cries; big enough to give each monster its own set |
| [ZOMBIE VOICES SFX Pack](https://darkfantasystudio.itch.io/zombie-voices) | Dark Fantasy Studio | €2.99 | Royalty-free, commercial OK; editing not mentioned; no AI used | WAV + MP3, 40 sounds | Groans, snarls, creature vocalisations | ★★ | Ghouls and other undead in the crypt; cheap, same studio as earlier picks |
| [Crafts & Tools Sound Effects](https://ad-sounds.itch.io/crafts-tools-sound-effects) | AD Sounds | $4.99 (50% off $9.99) | Commercial OK, modify OK, no credit; no resale or redistribution; no AI used | 200+ files (format not stated) | Hammering, working on metal, sawing, digging, water, each with separate layers | ★★★ | Crafting sounds (the first ones with a clear licence) and foundry one-shots; same studio as batch 2's gore and melee packs |
| [Horror Game Ambiences](https://levivb.itch.io/horror-game-ambiences) | LeviVB | $9 | Commercial OK, modify OK, credit optional; no resale or redistribution as sounds | WAV, 70 loops (54 min) | Ambience beds, designed horror ambiences, room tones, rain and wind | ★★★ | Crypt and flesh pit beds; room tones are good for a quiet layer under the music |
| [Fantasy Ambiences](https://cyberleaf.itch.io/fantasy-ambiences) | Cyberleaf Studio | $9 | "Unrestricted" commercial or non-commercial use (included licence) | 17 seamless loops (53 min) | Dungeon I and II, Hellish Dungeon I and II, Cave, Mines, Temple | ★★ | Hellish Dungeon for the deeper floors, Mines as a starting point for the foundry; same studio as batch 3's Horror Ambiences |

Batch 4 looked at and skipped:

- [Dwell: Long-Form Place Beds](https://csaf.itch.io/dwell-place-beds): crypt, forge, machine hall and sewer beds with loop points and a clear licence, but the page discloses AI assistance.
- [Bio Vault](https://chiewaters.itch.io/bio-vault): isometric flesh and organ props (a perfect theme), but tagged AI-assisted and faux-3D rather than pixel art.
- [FX Pixel Series: Blood](https://xilurus.itch.io/fx-pixel-series-blood): page text allows commercial use but the listed licence is CC BY-NC-ND.
- [Pixeltier's Icons: Staves, Spellbooks, Orbs & Scrolls](https://pixeltier.itch.io/pixeltiers-icons-staves-spellbooks-orbs-scrolls): 16 px orbs, but the licence is struck through and the pack has moved into a bigger "Ultimate" pack. Worth finding that pack next week.
- [100 Orb Pack](https://xanthius.itch.io/100-orb-pack): 256 px painted orbs, not pixel art, and no full licence.
- [Undead Pixel Monster Pack](https://raharlpixel.itch.io/undead-pixel-monster-pack): licence fine, but front-facing only with no walk, hurt or death.
- [Isometric Goblin Pack](https://philtacular.itch.io/pixel-art-tileset-isometric-goblin-pack): same 32 px iso grid as batch 1's dungeon pack, but goblin camp props don't fit a biome we need.
- [Blacksmith Sounds Pack](https://audiopixel.itch.io/blacksmith-sounds-pack) (€18.99), [Ancient Caves Ambiences](https://rawambience.itch.io/ancient-caves-ambiences) (drips), [Dungeon Ambience](https://gravity-sound.itch.io/dungeon-ambience) (65 loops with drips and chains), [Creature Voices](https://rawambience.itch.io/creature-voices-sound-effects): no licence text on the page. Gravity Sound's is the best crypt fit if the terms check out.
- [Slot Machine Sound Effects](https://joelheath42.itch.io/slot-machine-sound-effects): no licence stated. [Cards And Casino](https://indiesfx.itch.io/indiesfx-s025c) (fruit machine roll, stop and bonus sounds): terms only in an included PDF.
- Couldn't open (site error), so not checked: [Casino Slot Machine SFX](https://gravity-sound.itch.io/casino-slot-machine-sfx), Fusehive's [mechanical fruit machine](https://fusehive.itch.io/mechanical-fruit-machine-slots-sound-effects-library-retro-analog-slot-game-soun) and [progressive slots](https://fusehive.itch.io/progressive-slots-and-classic-fruit-machines-casino-slot-game-royalty-free-sound) libraries, [CREATURE Sfx pack](https://darkfantasystudio.itch.io/creature-sfx-pack), [Cave Interior Atmosphere Loops](https://asaksfx.itch.io/cave-interior-atmosphere-loops), and OpenGameArt's [loopable dungeon ambience](https://opengameart.org/content/loopable-dungeon-ambience). Try these first next week.
- Gaps still open: slot machine sounds (reels, lever, jackpot) with a clear licence, 16 px currency-orb icons, and isometric tiles for the foundry and flesh pit.

## Batch 5 (18 Dec 2026)

This week goes after the gaps batch 4 left open: isometric tiles, currency orbs and crafting gems, slot machine
sounds, and a dripping-crypt bed with a clear licence. Every licence below was read on the pack's own page today.
Last week's "couldn't open" pages (Gravity Sound's slot SFX, the two Fusehive slot libraries, CREATURE Sfx, Cave
Interior Atmosphere Loops, OpenGameArt's loopable dungeon ambience) still wouldn't load, so they stay unchecked.

### Monsters

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [UNDEAD Enemy Pack 2](https://fangondev.itch.io/undead-enemy-pack-2) | FangonDev | Dark Mage free; full pack price not shown | Commercial OK, modify OK, credit optional; no resale; not for AI; no AI used | 32 × 32 (tag) | Dark Mage, Dark Brawler (transforms) and Dark King (summons a shield), each with idle, walk/run, attacks, hurt, death | ★★★ | Sequel to batch 3's Undead Pack 1, so they'd match: undead casters for the crypt and the Dark King as a mini-boss |

### Biome tiles and props (isometric)

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Fantasy Isometric Pixel Art Pack](https://kabukidanshi.itch.io/fantasy-pixel-art-pack) | Kabukidanshi | PWYW | Commercial OK **with credit**; no redistribution; no AI used | 32 × 32, **32 × 16** and 16 × 16 | Dungeon floor and wall tiles, items, some animated | ★★ | Same 32 × 16 diamond as our world, so a quick test of tiles that drop straight in; plain dungeon, so it'd need a biome recolour |
| [Isometric Castle Dungeon](https://sythpixie.itch.io/isometric-castle-dungeon) | sythpixie | PWYW | Commercial OK **with credit** (artist's reply on the page; no formal licence text); no AI used | 32 px iso | 70+ objects, 3 block designs in 2 sizes, 11 outline forms | ★★ | Dungeon props and blocks with outlines; a base to repaint as flooded crypt or foundry pieces |

### Crafting materials and currency orbs

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [32x32 Pixel Art Gem Icon Pack](https://saikofae.itch.io/32x32-pixel-art-gem-pack) | saikofae | $4.20 (16% off $5) | Commercial OK, modify OK, credit appreciated; no resale; AI not mentioned | 32 × 32 (draw at half size) | 120 cut jewels in 12 colours, 60 crystal shards, ~26 named gemstones, pearls; outlined versions | ★★ | Biome crafting materials: one shard colour per biome, named gems for the rare "signature" drops |
| [Magic Sphere](https://wenrexa.itch.io/item-magics) | Wenrexa | PWYW | CC0 (page devlog "License Free CC0"); no AI used | 16 to 512 px exports | 35 glowing magic spheres in every size | ★★ | Currency orbs for rerolling and adding affixes; hand-drawn rather than pixel art, so check the 16 px export reads well next to our icons |

### Sounds

| Pack | Artist | Price | Licence | Format | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Monster Vocalization Sound Pack](https://morphonaut.itch.io/monster-vocalization-sound-pack) | MorphonautAudio | $2+ | CC0; no AI used | 103 sounds (file type not stated) | Raw growls, roars, hisses, screeches: undead, golem, troll, banshee, minotaur and more | ★★★ | Cheap CC0 voices for every monster (undead groans for the crypt, golem for the foundry); raw, so trim and pitch down |
| [10 Dungeon Drones](https://davelindsay.itch.io/10-dungeon-drones) | Dave Lindsay | $1 (90% off $10) | CC-BY 4.0 (**credit "Dave Lindsay"**); no redistribution; no AI used | WAV 48 kHz/24-bit, 10 loops | 10 loopable dungeon drone ambiences | ★★★ | The `ambience` bed per biome, replacing the synthesised cathedral drone; a clear licence for once |
| [Blood, Flesh, Bones Sound Pack 1](https://magicsoundeffects.itch.io/blood-flesh-bones-sound-pack-1) | Magic Sound Effects | $4.50 (70% off $15) | Commercial OK, unlimited projects, modify OK; no standalone redistribution (one line says "one commercial project", fine for us); AI not mentioned | WAV + OGG, 300 sounds | 136 blood/flesh/gore and 164 bone/crunch sounds | ★★ | Flesh pit one-shots and squelches, plus `kill` and `crit` variety; same studio as batch 4's Infernal Creature Vocalizations |
| [Demon Vocalizations](https://magicsoundeffects.itch.io/demon-vocalizations) | Magic Sound Effects | $12 | Same terms as above; AI not mentioned | WAV + OGG, 168 sounds | 16 attacks, 16 deaths, 16 pains, 16 growls, 16 roars, laughs, idles, snarls | ★★ | Demon and Warden voices if Infernal Creature Vocalizations isn't enough; the laughs would suit a boss |
| [Pachinko/Slots Jackpot Sounds](https://otabe.itch.io/pachinkoslots-jackpot-sounds) | otabe | $3+ | Any project incl. commercial, no credit (page text); AI not mentioned | WAV, 5 sounds | Five jackpot fanfares from Japanese pachinko and slot machines | ★ | The slot machine jackpot, pitched down and run through reverb; no reels or lever, so still only part of the gap |

Batch 5 looked at and skipped:

- [Monogon Isometric Dungeon](https://maxparata.itch.io/monogon-isometricdungeon): 1000+ iso dungeon sprites, but CC BY-ND (no recolouring).
- [Isometric Isolation](https://zatoart.itch.io/isometric-isolation): free version is non-commercial only; the paid one is fine but it's villages and forests.
- [Tiny Dungeons: Hell Biome](https://roupiks.itch.io/tiny-dungeons-hell-biome): licence fine and animated enemies, but 16 px top-down.
- [Undead Asset Pack](https://deepdivegamestudio.itch.io/undead-asset-pack): 16 px, idle animation only.
- [Free 32x32 Isometric Tile Pack](https://kyle-d.itch.io/free-isometric-tile-pack): only 8 grass and ground tiles, and the custom terms clash with the CC-BY tag.
- [Dark Dungeon Ambience Vol. 1](https://juanjosound.itch.io/dark-dungeon-ambience-vol-1): free, but no seamless loops, full terms only in an included text file, and AI cover art.
- [Universal Slots Sound Effects Library](https://fusehive.itch.io/universal-slots-sound-effects-library-modern-online-slot-game-sounds-win-tunes): $299.99, upbeat online-casino sounds, and no licence on the page.
- [Coin Payout](https://floraphonic.itch.io/coin-payout) (coins on a metal tray plus a jackpot coin loop, a good slot fit), [Scary Monster Sounds](https://floraphonic.itch.io/scary-monster-sounds), [Magic Orb Icon Pack](https://aami-marlowe.itch.io/magic-orb-icon-pack), [Pixel art assets: Forge](https://erien.itch.io/pixel-art-assets-forge) (iso forge with anvil and cauldron), [Gnarly Horror Tiles](https://wolfshadestudios.itch.io/gnarly-2d-pixel-art-horror-tiles) (flesh and blood-pool tiles), [Isometric Tiles: Lava River](https://isotileuniverse.itch.io/isometrictiles-lavariver-set-01): no licence on the page. Floraphonic's coin payout and Erien's forge are worth asking about.
- [Flesh And Blood SFX Pack](https://stormwave-audio.itch.io/flesh-and-blood-sfx-pack) and [RPG Dungeon Sounds Pack](https://placeholder-assets.itch.io/rpg-dungeon-sounds-pack) (chains, drips, gates): terms only in an included PDF.
- Gaps still open: slot machine reel spin and lever sounds with a clear licence, isometric tiles that already look like a foundry or flesh pit (everything iso so far is plain dungeon), and pixel-art 16 px currency orbs.

## Batch 6 (25 Dec 2026)

This week goes after the gaps batch 5 left open: slot machine reel and lever sounds, biome tiles that already look like
hell or a foundry, and 16 px icons for currency orbs. Every licence below was read on the pack's own page, but the
reader often served a saved copy (some from October), so re-check price and licence before buying or downloading.
Only the page text could be read, not the preview pictures, so **Fit** is judged on sizes, animations and descriptions.

### Monsters

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Cultist Enemy Pack](https://clembod.itch.io/cultist-enemy-pack) | Clembod | $7.50 | Commercial OK, modify OK, credit optional; no resale or redistribution; no AI used | 45 × 42 (cultist, twisted cultist), 108 × 59 (big), 106 × 76 (assassin) | 4 side-scroller cultists, each with idle, walk/run, attack, hit, death; plus a fireball with impact, a "twist" transformation and a vanish/ambush | ★★★ | Blood Altar worshippers: a caster, a brute and an ambusher that match each other, with every row we need |
| [Horror Enemy Pack](https://ashdeal.itch.io/horror-enemy-pack) | AshDeal | PWYW | Commercial OK, modify OK; no resale or redistribution; credit not mentioned; no AI used | 64 × 64, 112 × 48 and 48 × 32 canvases, drawn at a 32 px scale | Mad Ghost, Mage, Abomination and a cat, each with walk/move, attack, hit, death | ★★ | The Abomination for the flesh pit and the ghost for the crypt; free to try. The page doesn't say which way they face |
| [32px Blood Mage](https://kanmandev.itch.io/32px-blood-mage-pixel-art) | kanmandev | Demo free; full pack $2 | Commercial OK, modify OK, credit optional; no resale; not for AI training; AI use not mentioned | 48 × 32 canvas, 32 × 32 projectile | Idle, walk, cast, melee, hurt, death, plus projectile flight and hit; Aseprite files | ★★ | A cheap blood caster for the Blood Altar, at the same scale as the knight |

### Biome tiles and props (isometric)

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Infernus Tileset](https://pvgames.itch.io/infernus-tileset) | PVGames | PWYW | Commercial OK and editing OK, **from the artist's replies in the comments**; no formal licence text; no AI used | made for a 32 px grid | 600+ hellscape tiles tagged isometric: modular walls and buildings, bone piles, animated lanterns, candles and candelabras | ★★ | The first iso set we've found that is already hell-themed. The page calls it "2.5D", so check that it reads as pixel art and that its angle matches our 32 × 16 diamond; get the licence in writing first |

### Crafting materials and currency orbs

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Raven Fantasy: Magic and Enchantment Items](https://clockworkraven.itch.io/raven-fantasy-pixel-art-rpg-icons-magic-and-enchantment-items) | Clockwork Raven | $1.40 (30% off $2) | Commercial OK, modify OK, credit optional; no resale or redistribution; full terms on a linked page (not opened); no AI used | 16 × 16 and 32 × 32 | 70 icons of runestones, magic items and enchanting objects, with a dark outline | ★★★ | Currency for rerolling and adding affixes: runestones instead of orbs, already 16 px and outlined like our icons |

### Sounds

| Pack | Artist | Price | Licence | Format | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Old slot machine, 1970s one-armed bandit](https://freesound.org/people/YleArkisto/sounds/316887/) | YleArkisto | Free (Freesound login) | CC-BY 4.0 (**credit "YleArkisto"**) | WAV 48 kHz/24-bit, 1 recording, 56 s | A real mechanical Aristocrat machine on tape: coins in, lever pull, a big win, coins falling into a metal cup | ★★★ | The slot machine's lever, payout and jackpot, cut from one recording; old, mechanical and grim rather than online-casino bright |
| [Looped Slot Machine](https://freesound.org/people/portwain/sounds/261118/) | portwain | Free (Freesound login) | CC0 | WAV 44.1 kHz/16-bit, 1 loop, 49 s | A looping slot machine with some coin and button sounds, recorded in an airport | ★★ | The reel-spin loop, pitched down. Pairs with Krokulator's CC0 [lever.wav](https://freesound.org/people/Krokulator/sounds/696746/) (0.6 s) for a separate lever clunk |
| [Industrial Ambient Sound](https://mathias-wenzel.itch.io/industrial-ambient-sound) | Mathias Wenzel | $1.24 | Commercial OK, modify OK, credit optional; no resale; meant for independent teams (roughly ten people or fewer); full text in the zip; AI not mentioned | WAV 44.1 kHz/16-bit mono, 61 sounds (31 loops) | 4 scene loops plus machine hum, motors, engines, mechanisms, air vents and steam valves | ★★★ | The foundry: short loops to attach to each machine and vent, over batch 3's Factory bed |
| [Dungeon Ambience & Dark Drones](https://kcs-llc.itch.io/dungeon-ambience-dark-drones-desolate-crypt-assets) | KCS-LLC | $2.99 | Royalty-free, commercial OK, no credit; editing and redistribution not mentioned; no AI used | WAV 44.1 kHz stereo, 10 sounds (1.5 to 4 s) | Drip echo loop, low drone, wind howl, rattling iron gate, crypt whispers, metal clang, stone rumble | ★★ | Crypt one-shots scattered over a longer bed; too short to be the bed itself |
| [INVENTORY Sfx pack](https://darkfantasystudio.itch.io/inventory-sfx-pack) | Dark Fantasy Studio | €2.99 | Royalty-free, commercial OK; editing and redistribution not mentioned; no AI used | WAV, 30 sounds | Select, scroll, grab, drop, equip, tab switch, confirm, error, sort | ★★ | `equip`, `pickup`, `ui` and the stash; same studio as batch 3's UI Activation pack |

Batch 6 looked at and skipped:

- Licence fine, just not picked this week: [Enemies Fantasy](https://luizmelo.itch.io/enemies-fantasy) (LuizMelo, CC0, $12, 4 animated characters), [Dark Fantasy Icon Pack](https://meikyu.itch.io/dark-fantasy) (73 icons at 16 px, $2), [Intense Gore Sounds](https://levivb.itch.io/intense-gore-sounds) (188 sounds, $15; we already list two gore packs), [STEAM Sfx pack](https://darkfantasystudio.itch.io/steam-sfx-pack) (€2.99, a second foundry option), [WOF_slots1](https://freesound.org/people/fugacious/sounds/145538/) (CC-BY, but has a Wheel of Fortune bell), [Cultist enemy character pack](https://sangoro.itch.io/cultist-enemy-character-pack) (CC-BY, but top-down).
- AI-assisted (says so on the page): [Demon 2D sprites](https://crumbaker.itch.io/demon-2d-sprites), [Lava Forge Tileset](https://stonebit-studio.itch.io/lava-forge-tileset-3232), [Lava Forge Dungeon Pixel Pack](https://godboyhappy.itch.io/lava-forge-dungeon-pixel-pack), [Undercrypt Collection](https://hagnok0768.itch.io/undercrypt-collection), [Isometric Dungeon & Interiors Kit](https://leckie1989.itch.io/isometric-dungeon-interiors-kit), [Gridwright Isometric Graveyard & Crypt](https://gridwrightstudio.itch.io/isometric-graveyard-crypt-pixel-art-halloween-tileset), [Free Slot Machine Sounds](https://moneywithjjcom.itch.io/free-slot-machine-sounds), [The Sunken Choir](https://csaf.itch.io/the-sunken-choir). The three isometric kits (Undercrypt, Interiors, Graveyard) sit on our exact 32 × 16 grid, so they're the ones to revisit if the no-AI rule ever changes.
- [Haunted Loops](https://jamkit.itch.io/haunted-loops-30-seamless-synth-horror) (30 seamless horror loops, $3.99): only the page text and readme are AI-assisted, the audio isn't. Skipped to be safe; Dave's call.
- [Slot Machine](https://freesound.org/people/lukaso/packs/4497/) (lukaso, 12 clean reel start and stop sounds): the two checked are Sampling+ 1.0, which limits passing on the original files to non-commercial use. [Lever-pull one-armed bandit](https://freesound.org/people/Timbre/sounds/316931/): non-commercial, but it's cut from the YleArkisto recording above, so we can make our own.
- [Cultist Horror Sprites](https://elthen.itch.io/2d-pixel-art-cultist-horror-sprites/purchase) (Elthen, $6) and [Fantasy Enemy Orbs](https://quillgrafit.itch.io/fantasy-enemy-orbs-16x16-px): no licence on the pages read. For Elthen that was only the purchase page; the main page may state it, as batch 1's demon does.
- [Isometric Dungeon Tileset](https://nilsen303.itch.io/isometric-dungeon-tileset) (free) and [BluNotes's Free Souls-like Music](https://blunotes.itch.io/blunotess-free-souls-like-music) (boss, world and ambience tracks): "use it for whatever" wording that never mentions commercial use. Both are worth a quick question to the artist.
- [Colossal Boss Battle Theme](https://opengameart.org/content/colossal-boss-battle-theme) (CC-BY 3.0, looped version included): the composer's own site now asks people to get in touch before using music from it, so ask first.
- Wrong size: [Isometric Tiles](https://devilsworkshop.itch.io/isometric-tiles-pixel-art) (CC0, 64 px, bright outdoor blocks), Screaming Brain Studios' [floor](https://screamingbrainstudios.itch.io/isotilepack) and [wall](https://screamingbrainstudios.itch.io/isowallpack) packs (CC0, 128 px floors).
- [32 x 32 Pixel Isometric Tiles](https://scrabling.itch.io/pixel-isometric-tiles): listed as CC-BY but the page's own terms conflict, and no dungeon tiles. [Dungeon Ambience + Footsteps](https://jelyqs.itch.io/dungeon-ambience-footsteps-sfx-40-dungeon-sounds-wav-ogg): licence fine, but thin synthesised sounds when we want recorded weight.
- Couldn't open: [Casino Slot Machine SFX](https://gravity-sound.itch.io/casino-slot-machine-sfx) and Fusehive's [mechanical fruit machine](https://fusehive.itch.io/mechanical-fruit-machine-slots-sound-effects-library-retro-analog-slot-game-soun) (third week running, so stop retrying), OpenGameArt's [loopable dungeon ambience](https://opengameart.org/content/loopable-dungeon-ambience), [DUNGEON NOISE Sfx pack](https://darkfantasystudio.itch.io/dungeon-noise-sfx-pack), [UNHALLOWED boss track](https://joelmakesmusic.itch.io/unhallowed), [Casino & Slots](https://ahustga.itch.io/casino-slots/devlog/1735125/version-20-chips-cards-and-dice-from-real-recordings).
- Gaps still open: clean single reel-stop sounds (the slot recordings above need cutting up), isometric flesh pit and foundry tiles made without AI, a long dripping-crypt bed, and more boss music with a clear licence.

## Batch 7 (1 Jan 2027)

This week goes after the gaps batch 6 left open: boss music, a long dripping-crypt bed, a flesh pit bed, separate
reel-stop sounds and foundry tiles. It also adds the first interface kit since batch 2. Each licence below was read on
the pack's own page, but often from a saved copy, so re-check price and licence before buying or downloading. Only the
page text could be read, not the preview pictures or the audio, so **Fit** is judged on sizes, animations and descriptions.

### Monsters

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Dark Fantasy Big Boss 1](https://zneeke.itch.io/dark-fantasy-big-boss-1) | zneeke | Free version; full pack $3 | Commercial OK, modify OK; no resale or redistribution, even modified; not for AI training or NFT projects; no AI used | 80 × 64 canvas, effects 48 × 48 | Idle, walk, 3 attacks, a summon, hit, death; PNG and Aseprite files. The free version has idle, walk, one attack, hit and death | ★★★ | A new boss next to the Warden (56 px): every row we need, and a summon attack for a phase change. Try the free version first |
| [Undead Gentleman](https://spellsoftpixel.itch.io/undead-gentleman) | SpellSoft Pixel | $6.99 | Commercial OK, modify OK; no redistribution or resale, even modified; no AI used | 63 px tall when idle | Idle 12, walk 16, attack 6, hurt 4, death 8 frames | ★★ | A crypt elite or mini-boss; same artist as batch 2's gothic interface kit. About twice the knight's height, and only one attack |

### Biome tiles and props (isometric)

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Isometric Sci-Fi Industrial set](https://tauront7.itch.io/isometric-sci-fi-tile-set) | Tauront | $2 | Commercial OK, modify OK, **credit required**; no redistribution or resale, even modified; no AI used | 32 × 32 (tag) | Floor, wall, stairs, footbridge, railings, ladder, spilled oil; animated doors, oil barrel, vent, cables, wall panel and elevator | ★★ | The closest iso foundry set so far: vents, bridges, barrels and a lift. It's purple sci-fi, so it needs a rust-and-ember recolour and the computers left out; check its angle against our 32 × 16 diamond |

### Interface kits

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Pixel Dark Fantasy GUI](https://finnmercury.itch.io/pixel-souls-like-gui) | Finnmercury | $1.11 (25% off $1.49) | Commercial OK, modify OK, **credit "Finnmercury"**; no resale, even modified; not for NSFW projects; AI not mentioned | item slots for 16 × 16 icons | Health and stamina bars, healing potions, **boss bar**, menu selector, item slots, menu corners, sliders, checkboxes; Aseprite file | ★★★ | A Souls-like HUD and boss bar whose slots already fit our 16 px icons. Same artist as the Ultimate Dark Fantasy UI we skipped in batch 2 for having no licence; this one states it |

### Spell and hit effects

| Pack | Artist | Price | Licence | Size | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [Super Pixel Blood FX Pack 1](https://untiedgames.itch.io/super-pixel-blood-fx-pack-1) | Untied Games | $3.49 (sale, normally $6.99) | Commercial OK **with credit**; no reselling the asset itself; editing not mentioned in the summary (full text in a linked file, not opened); no AI used | 32 × 32 and 64 × 64 | 10 animated effects (3 streams, 3 bursts, 4 splashes), each in 6 colours; single frames and sheets | ★★★ | More variety on hits and kills next to the Blood FX we already use; the streams suit the vat and the Blood Altar |

### Sounds

| Pack | Artist | Price | Licence | Format | What's in it | Fit | Would be used for |
|---|---|---|---|---|---|---|---|
| [RPG Bosses](https://ppeak.itch.io/rpg-bosses) | PPEAK (Preston Peak) | $12 (25% off $16) | Commercial OK **with credit "PPEAK"**; links to CC-BY 4.0; no AI used | WAV 48 kHz/24-bit, 13 tracks | Two boss battles, each with its own entrance and 2 stingers; 2 bell tracks; 3 combat loops. Loops are seamless | ★★★ | Two matching boss sets, one for the Warden and one for the Oculus: entrance when they wake, stingers for phases, a bell for the kill. Cheaper than batch 3's Intersonic pack |
| [Heart of Sin (loop version)](https://farbeyond-studio.itch.io/heart-of-sin) | FarBeyond Studio | Free / PWYW | CC-BY 4.0 (**credit "Music by FarBeyond Studio"** and link); AI not mentioned | ZIP, 55 MB (file type not stated), 1 track | One epic dark fantasy loop | ★★ | A free boss or arena loop to test before paying for a pack |
| [Water Dripping in Cave](https://freesound.org/people/Sclolex/sounds/177958/) | Sclolex | Free (Freesound login) | CC0 | WAV 48 kHz/16-bit stereo, 1 min 30 s | Dripping water, heavily processed into a dark, echoing cave or dungeon background | ★★★ | The flooded crypt's bed. Not stated as a loop, so crossfade the ends. Real crypt drips to layer on top: frederic.font's [Water drops in crypt](https://freesound.org/s/322268) (CC-BY 4.0, 1 min 10 s, a Roman crypt in Arles) |
| [Heartbeat sound (with gurgling)](https://freesound.org/people/LookIMadeAThing/sounds/250846/) | LookIMadeAThing | Free (Freesound login) | CC0 | WAV 44.1 kHz/24-bit stereo, 3 min 48 s | A steady heartbeat with a wet gurgling layer | ★★★ | The flesh pit's bed: the walls have a pulse. Slow it down and pitch it lower; also works for low health. For wet one-shots on top: KVV Audio's [Flesh Manipulation 01](https://freesound.org/people/KVV_Audio/sounds/796506) (CC-BY 4.0, 9 s) |
| [Mechanical Sounds](https://opengameart.org/content/mechanical-sounds) | BMacZero | Free | CC0 | WAV, 9 files | Clank, 2 light clunks, rattle, 2 squeaky clicks, 2 mechanical movements, typewriter | ★★ | Separate reel stops (clank and clunks) and the lever (squeaky click), over batch 6's reel-spin loop; also small foundry one-shots |

Batch 7 looked at and skipped:

- Licence fine, just not picked this week: [Dark Spell Effects](https://creativekind.itch.io/dark-spell-effects) ($4.80, 7 dark lightning and slash effects, frames up to 256 × 320), [Soulslike UI Kit](https://director-prince.itch.io/soulslike-pixel-art-ui-kit-abyssal-blood-themes) (CC0, free, a small blood-red inventory frame and bars; a good free test), [Dark Orchestra: Dark Fantasy](https://cyberleaf.itch.io/dark-orchestra-dark-fantasy) ($20.40, 38 tracks), [Dark Fantasy Music I](https://elvgames.itch.io/dark-fantasy-music-i) ($4.99, 5 loopable tracks, credit needed), [Dripping in Cavern](https://freesound.org/people/iainmccurdy/sounds/816061) (CC-BY 4.0, 64 s of real drips), [Dark Fantasy Boss Battles](https://bt-loops.itch.io/dark-fantasy-boss-battles) ($139).
- Penusbmic's [Lord of Flames](https://penusbmic.itch.io/the-dark-series-lord-of-flames-boss), [Tarnished Widow](https://penusbmic.itch.io/the-dark-series-the-tarnished-widow-boss) ($4.99 each, commercial and edits OK) and [Heart Hoarder](https://penusbmic.itch.io/the-dark-series-the-heart-hoarder-boss) ($1.50, commercial OK from a comment reply): full boss animation sets with great themes for the foundry and flesh pit, but no page states the frame size. Worth Dave looking at the previews.
- [Sinner](https://gabry-corti.itch.io/sinner) ($3, 112 × 80, all five rows): commercial OK, but editing isn't mentioned and we'd need to recolour. Worth asking.
- AI-assisted: [Meat Compiler](https://saisudan.itch.io/meat-compiler) (CC0, but made with AI generators). [Reelhouse 00](https://csaf.itch.io/reelhouse-00-free-casino-sound-effects-sampler) (free lever pulls, reel spins and stops) is the exact slot machine gap, but its own page wouldn't open; a [third-party listing](https://github.com/skyzhao1223/free-for-creators/issues/32) says the sounds come from AI-assisted code and the cover is AI-made.
- [Isometric Pipes](https://darkmoonfire.itch.io/isometric-pipes): a good foundry theme, but CC BY-SA.
- [Tearing Flesh (Slime)](https://freesound.org/s/587388): non-commercial only.
- No licence on the page: [Monster's Belly](https://finalbossblues.itch.io/monsters-belly) ($2, a full flesh biome with meat walls, tentacles and a beating heart; not listed as isometric, but the best flesh pit theme found, so worth asking), [Horror Ambiences](https://hoveaudio.itch.io/horror-ambiences-sound-effects-pack), [Morphing Organic Textures](https://asaksfx.itch.io/morphing-organic-textures), [Shattered Souls](https://kuma-san.itch.io/shattered-souls-dark-fantasy-orchestral-music-pack), [Dark Fantasy Loops](https://loopnpixel.itch.io/dark-fantasy-loops), [Dark Fantasy Battle Track](https://thomas-brunet.itch.io/dark-fantasy-battle-track-free), [Ambience with heartbeat](https://thedevilorscares.itch.io/ambience-with-heartbeat), [Soulslike Vitals/UI](https://planettycoon.itch.io/soulslike-vitalsui), [Basilisk boss battle loop](https://opengameart.org/content/basilisk-boss-battle-loop), [Spooky Casino](https://fusehive.itch.io/spooky-casino-slot-game-sounds-scary-music-and-sound-effects-library-for-horro) (also $297).
- Terms too thin or only on a linked page: [Goliath boss music](https://stevenmcdonaldmusic.itch.io/goliath-dark-fantasy-boss-battle-music) ($25, "use it in anything" in a comment only), [Free Dark Fantasy Music](https://lisetteamago.itch.io/free-dark-fantasy-music) ("royalty free", nothing on games or editing), [Worlds of Shadows](https://gamingloops.itch.io/worlds-of-shadows), [Casino Essentials](https://344audio.itch.io/casino-essentials) (and no slot sounds), [Mechanical pack](https://www.freesound.org/people/designerschoice/packs/43618/) (royalty-free per the page, but no named licence per sound).
- Wrong style: [2D Sideview Boss Creature](https://engvee.itch.io/free-2d-sideview-boss-creature) (192 px and up, not pixel art scale), [Boss Battle Loop](https://opengameart.org/content/boss-battle-loop) (CC0, but tagged "space").
- Couldn't open: [CRAWLER Sfx pack](https://darkfantasystudio.itch.io/crawler-sfx-pack), [Evil UI](https://lone-ghost.itch.io/evil-ui).
- Gaps still open: isometric flesh pit tiles with a clear licence, iso foundry tiles that don't need a sci-fi recolour, and pixel-art currency orbs.
