# TF2 Item Metadata Fixes Vol. 2

A collection of Team Fortress 2 item metadata corrections for `items_game.txt`.

This project changes item definitions and metadata only. It does not add or modify models, textures, sounds, or other game assets. Sound-related entries below assign existing TF2 sound files to item definitions; they do not include new audio files.

The edited file is based on the December 10, 2026 in-game `items_game.txt` supplied for this project.

## 1. Item Type Reclassifications

The following item-specific item types were changed:

| Item | Previous type | New type |
|---|---|---|
| Master's Yellow Belt | Hat | Headband |
| Horseless Headless Horseman's Head | Hat | Holiday Hat |
| Cadaver's Cranium | Hat | Hair |
| Hero's Hachimaki | Bandana | Headband |
| Humanitarian's Hachimaki | Bandana | Headband |
| MONOCULUS! | Hat | Holiday Hat |
| The Skull Island Topper | Hat | Holiday Hat |
| Soldered Sensei | Hat | Headband |
| The Filamental | Mask | Lantern |
| Respectless Robo-Glove | Hat | Glove |
| The Hidden Dragon | Costume | Headband |
| The Trepanabotomizer | Hat | Headache |
| Pin Pals | Costume | Mascot |
| Bozo's Bouffant | Costume | Hair |
| The Corpsemopolitan | Costume | Refreshment |
| Teutonkahmun | Costume | Crown |
| The Larval Lid | Hat | Infestation |
| Antarctic Parka | Coat | Parka |
| Forgotten King's Pauldrons | Costume | Armor |
| Bone-Cut Belt | Costume | Armor |
| Crusader's Getup | Apparel | Uniform |
| Aloha Apparel | Apparel | Shirt |
| Paka Parka | Coat | Parka |
| Death Stare | Mask | Bones |
| Under Cover | Costume | Bandages |
| Das Naggenvatcher | Hat | Helmet |
| Sole Mate | Hat | Fish |
| Herzensbrecher | Cosmetic Item | Life Support |
| Beep Man | Cosmetic Item | Electronic Device |
| Tiny Texan | Hat | Robotic Head |
| Wandering Wraith | Hat | Ghost |
| The Hook, Line, and Thinker | Hat | Headache |
| Reindoonihorns | Hat | Headphones |
| Mooshanka | Hat | Antlers |
| Horror Shawl | Hat | Hood |
| Demonic Dome | Hat | Helmet |
| Mannhattan Protect | Hat | Safety Apparatus |

The first 24 entries change an item's classification. The remaining 13 add a more specific item-level type in place of the broader type inherited from the item's prefab.

## 2. Additional Item Type Corrections

These two item-specific types were also corrected:

| Item | Previous type | New type |
|---|---|---|
| The Nabler (Robotic Boogaloo set) | Mask | Robotic Head |
| Esprit De Corps | Jacket | Suit |

## 3. Item Type Localization Key Corrections

Added the missing `#` prefix to the item-type localization key for:

- The Teufort Tooth Kicker
- The Texas Half-Pants
- The Lacking Moral Fiber Mask
- The Menpo
- The K-9 Mane
- The Foppish Physician
- The Distinguished Rogue
- Der Wintermantel
- Doc's Holiday
- The Lonesome Loafers
- The Danger
- The King of Scotland Cape

## 4. Backpack Pickup / Drop Sound Assignments

These changes assign existing sound files to item definitions. Where an item has separate pickup and drop values, both are listed.

| Item / definition | Pickup sound | Drop sound |
|---|---|---|
| Heavy's Fists (regular stock item definition, Defindex 5) | `ui/item_boxing_gloves_pickup.wav` | Unchanged |
| The Neon Annihilator | `ui/item_metal_weapon_pickup.wav` | `ui/item_metal_weapon_drop.wav` |
| The Neon Annihilator (promotional duplicate definition) | `ui/item_metal_weapon_pickup.wav` | `ui/item_metal_weapon_drop.wav` |
| Random Droppable Paints Package | `ui/item_paint_can_pickup.wav` | `ui/item_cardboard_drop.wav` (unchanged) |
| Halloween Unfilled Spellbook | `ui/item_hat_pickup.wav` | `ui/item_hat_drop.wav` |
| Spellbook (base item definition) | `ui/item_paper_pickup.wav` | `ui/item_paper_pickup.wav` |
| Spellbook weapon definition (`TF_WEAPON_SPELLBOOK`) | `ui/item_paper_pickup.wav` | `ui/item_paper_pickup.wav` |
| Duck Badge | `ui/item_mtp_pickup.wav` | `ui/item_mtp_drop.wav` |
| The Crossing Guard | `ui/item_metal_weapon_pickup.wav` | `ui/item_metal_weapon_drop.wav` |
| The Hot Hand | `ui/item_rubber_pickup.wav` | `ui/item_hat_drop.wav` |
| Halloween Contract Package | `ui/item_pack_pickup.wav` | `ui/item_pack_drop.wav` |
| Secret Diary | `ui/item_metal_tiny_pickup.wav` | `ui/item_metal_tiny_drop.wav` |
| Gnome Dome | `ui/item_cardboard_pickup.wav` | `ui/item_cardboard_drop.wav` |
| Cadaver's Cranium | `ui/item_gooey_pickup.wav` | `ui/item_gooey_pickup.wav` |
| The Make Ogre | `ui/item_gooey_pickup.wav` | `ui/item_gooey_pickup.wav` |

### Definition notes

- **Heavy's Fists:** The pickup override belongs on the regular stock Fists definition (Defindex 5), not the separate upgradeable Fists definition (Defindex 195). The upgradeable definition is left unchanged, so it does not receive this custom pickup sound.
- **The Neon Annihilator promotional definition:** `Promo Neon Annihilator` is a duplicate item definition for The Neon Annihilator, not a separate weapon.
- **The Nabler:** Its existing robot-arm pickup and drop sounds are preserved; only its item type is changed to Robotic Head.
- **Spellbook definitions:** `Basic Spellbook` is the base item definition; `TF_WEAPON_SPELLBOOK` is the Spellbook weapon definition.
- **Halloween Transmogrifier:** No changes are made to it. Its existing inherited sound behavior is left alone.
- **Knife:** No pickup or drop sound change is included. Its original sound assignments are preserved.

## Summary

- 37 item-type reclassifications and more-specific item-level overrides (24 reclassifications and 13 more-specific overrides).
- 2 additional item-type corrections (The Nabler and Esprit De Corps).
- 12 item-type localization key prefix corrections.
- 15 item definitions with intended pickup and/or drop sound assignments changed.
- No new or modified models, textures, audio files, or other game assets.
