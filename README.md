# TF2 Item Metadata Fixes Vol. 2

## 1. Item Type Reclassifications

The following items have had their item types reclassified to better reflect their actual appearance or function.

| Item | Previous Type | New Type |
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

## 2. Item Type Localization Key Corrections

Added the missing `#` prefix to the item-type localization key for each of the following items.

This created a duplicate item type, causing these items to appear on the last page of the backpack when sorting by item type.

To the best of my knowledge, these are the only items affected by this problem:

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

**11 item-type localization keys corrected.**

## 3. Backpack Pickup / Drop Sound Overrides

Overrode the existing pickup and drop sounds for the following items:

### Cadaver's Cranium

| Sound | Previous | New |
|---|---|---|
| Pickup | `ui/item_hat_pickup.wav` | `ui/item_gooey_pickup.wav` |
| Drop | `ui/item_hat_drop.wav` | `ui/item_gooey_pickup.wav` |

### The Make Ogre

| Sound | Previous | New |
|---|---|---|
| Pickup | `ui/item_default_pickup.wav` | `ui/item_gooey_pickup.wav` |
| Drop | `ui/item_default_drop.wav` | `ui/item_gooey_pickup.wav` |

**2 items with backpack sound overrides.**

## Summary

- **37** item type reclassifications
- **11** item-type localization keys corrected
- **2** items with backpack sound overrides

**49 unique item definitions updated in total.**

*Cadaver's Cranium received both an item type reclassification and sound overrides, so the category counts overlap.*
