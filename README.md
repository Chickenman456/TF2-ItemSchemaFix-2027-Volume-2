# TF2 Item Metadata Fixes Vol. 2

A collection of Team Fortress 2 item metadata corrections. This project changes `items_game.txt` metadata only; it does not add or modify models, textures, or other game assets.

## Item Type Reclassifications

The following items have had their item types reclassified.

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

**37 item type reclassifications.**

## Item Type Localization Key Corrections

Added the missing `#` prefix to the item-type localization key for the following items:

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

These corrections address duplicate item-type entries that caused the affected items to sort incorrectly in the backpack.

**11 item-type localization keys corrected.**

## Backpack Pickup / Drop Sound Changes

The table below shows the sound assignment before the change and the intended new assignment. “No item-specific override” means the definition previously inherited its sound behavior rather than declaring its own sound.

| Item / Definition | Sound | Previous assignment | Changed to |
|---|---|---|---|
| Upgradeable TF_WEAPON_KNIFE | Drop | `ui/item_metal_weapon_drop.wav` | `ui/item_boxing_gloves_drop.wav` |
| Upgradeable TF_WEAPON_FISTS | Pickup | No item-specific override | `ui/item_boxing_gloves_pickup.wav` |
| The Neon Annihilator | Pickup | No item-specific override | `ui/item_metal_weapon_pickup.wav` |
| The Neon Annihilator | Drop | No item-specific override | `ui/item_metal_weapon_drop.wav` |
| Promo Neon Annihilator | Pickup | No item-specific override | `ui/item_metal_weapon_pickup.wav` |
| Promo Neon Annihilator | Drop | No item-specific override | `ui/item_metal_weapon_drop.wav` |
| Random Droppable Paints Package | Pickup | `ui/item_cardboard_pickup.wav` | `ui/item_paint_can_pickup.wav` |
| Halloween Unfilled Spellbook | Pickup | `ui/item_metal_scrap_pickup.wav` | `ui/item_hat_pickup.wav` |
| Halloween Unfilled Spellbook | Drop | `ui/item_metal_scrap_drop.wav` | `ui/item_hat_drop.wav` |
| Basic Spellbook | Pickup | No item-specific override | `ui/item_paper_pickup.wav` |
| Basic Spellbook | Drop | No item-specific override | `ui/item_paper_pickup.wav` |
| TF_WEAPON_SPELLBOOK | Pickup | No item-specific override | `ui/item_paper_pickup.wav` |
| TF_WEAPON_SPELLBOOK | Drop | No item-specific override | `ui/item_paper_pickup.wav` |
| Duck Badge | Pickup | `ui/item_paper_pickup.wav` | `ui/item_mtp_pickup.wav` |
| Duck Badge | Drop | `ui/item_paper_pickup.wav` | `ui/item_mtp_drop.wav` |
| The Crossing Guard | Pickup | `ui/item_wood_pole_pickup.wav` | `ui/item_metal_weapon_pickup.wav` |
| The Hot Hand | Pickup | No item-specific override | `ui/item_rubber_pickup.wav` |
| The Hot Hand | Drop | No item-specific override | `ui/item_hat_drop.wav` |
| Halloween Contract Package | Pickup | `ui/item_paper_pickup.wav` | `ui/item_pack_pickup.wav` |
| Halloween Contract Package | Drop | `ui/item_paper_pickup.wav` | `ui/item_pack_drop.wav` |
| Secret Diary | Pickup | `ui/item_paper_pickup.wav` | `ui/item_metal_tiny_pickup.wav` |
| Secret Diary | Drop | `ui/item_paper_pickup.wav` | `ui/item_metal_tiny_drop.wav` |
| Gnome Dome | Pickup | No item-specific override | `ui/item_cardboard_pickup.wav` |
| Gnome Dome | Drop | No item-specific override | `ui/item_cardboard_drop.wav` |
| Cadaver's Cranium | Pickup | `ui/item_hat_pickup.wav` | `ui/item_gooey_pickup.wav` |
| Cadaver's Cranium | Drop | `ui/item_hat_drop.wav` | `ui/item_gooey_pickup.wav` |
| The Make Ogre | Pickup | No item-specific override | `ui/item_gooey_pickup.wav` |
| The Make Ogre | Drop | No item-specific override | `ui/item_gooey_pickup.wav` |


## Summary

- **37** item type reclassifications
- **11** item-type localization key corrections
- **16** item / definition entries with pickup or drop sound changes

**49 unique item definitions** are covered by the item-type and localization changes; the sound section includes overlapping definitions as applicable.
