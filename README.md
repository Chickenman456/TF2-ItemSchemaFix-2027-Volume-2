# TF2 Item Metadata Fixes Vol. 2

The edited file is based on the Smissmas 2026 (December 8th 2026) in-game `items_game.txt`.

## 1. Item Type Reclassifications


**Implemented as per Dec 15 Patch**

| Item | Previous type | New type |
|---|---|---|
| ~~Master's Yellow Belt~~ | ~~Hat~~ | ~~Headband~~ |
| ~~Horseless Headless Horseman's Head~~ | ~~Hat~~ | ~~Holiday Hat~~ |
| ~~Cadaver's Cranium~~ | ~~Hat~~ | ~~Hair~~ |
| ~~Hero's Hachimaki~~ | ~~Bandana~~ | ~~Headband~~ |
| ~~Humanitarian's Hachimaki~~ | ~~Bandana~~ | ~~Headband~~ |
| ~~MONOCULUS!~~ | ~~Hat~~ | ~~Holiday Hat~~ |
| ~~The Skull Island Topper~~ | ~~Hat~~ | ~~Holiday Hat~~ |
| ~~Soldered Sensei~~ | ~~Hat~~ | ~~Headband~~ |
| ~~The Filamental~~ | ~~Mask~~ | ~~Lantern~~ |
| ~~Respectless Robo-Glove~~ | ~~Hat~~ | ~~Glove~~ |
| ~~The Hidden Dragon~~ | ~~Costume~~ | ~~Headband~~ |
| ~~The Trepanabotomizer~~ | ~~Hat~~ | ~~Headache~~ |
| ~~Pin Pals~~ | ~~Costume~~ | ~~Mascot~~ |
| ~~Bozo's Bouffant~~ | ~~Costume~~ | ~~Hair~~ |
| ~~The Corpsemopolitan~~ | ~~Costume~~ | ~~Refreshment~~ |
| ~~Teutonkahmun~~ | ~~Costume~~ | ~~Crown~~ |
| ~~The Larval Lid~~ | ~~Hat~~ | ~~Infestation~~ |
| ~~Antarctic Parka~~ | ~~Coat~~ | ~~Parka~~ |
| ~~Forgotten King's Pauldrons~~ | ~~Costume~~ | ~~Armor~~ |
| ~~Bone-Cut Belt~~ | ~~Costume~~ | ~~Armor~~ |
| ~~Crusader's Getup~~ | ~~Apparel~~ | ~~Uniform~~ |
| ~~Aloha Apparel~~ | ~~Apparel~~ | ~~Shirt~~ |
| ~~Paka Parka~~ | ~~Coat~~ | ~~Parka~~ |
| ~~Death Stare~~ | ~~Mask~~ | ~~Bones~~ |
| ~~Under Cover~~ | ~~Costume~~ | ~~Bandages~~ |
| ~~Das Naggenvatcher~~ | ~~Hat~~ | ~~Helmet~~ |
| ~~Sole Mate~~ | ~~Hat~~ | ~~Fish~~ |
| ~~Herzensbrecher~~ | ~~Cosmetic Item~~ | ~~Life Support~~ |
| ~~Beep Man~~ | ~~Cosmetic Item~~ | ~~Electronic Device~~ |
| ~~Tiny Texan~~ | ~~Hat~~ | ~~Robotic Head~~ |
| ~~Wandering Wraith~~ | ~~Hat~~ | ~~Ghost~~ |
| ~~The Hook, Line, and Thinker~~ | ~~Hat~~ | ~~Headache~~ |
| ~~Reindoonihorns~~ | ~~Hat~~ | ~~Headphones~~ |
| ~~Mooshanka~~ | ~~Hat~~ | ~~Antlers~~ |
| ~~Horror Shawl~~ | ~~Hat~~ | ~~Hood~~ |
| ~~Demonic Dome~~ | ~~Hat~~ | ~~Helmet~~ |
| ~~Mannhattan Protect (Engineer)~~ | ~~Hat~~ | ~~Safety Apparatus~~ |
| ~~Mining Light~~ | ~~Helmet~~ | ~~Lantern~~ |
| ~~Data Mining Light~~ | ~~Helmet~~ | ~~Lantern~~ |
| ~~Mr. Mundee's Wild Ride~~ | ~~Cosmetic Item~~ | ~~Mascot~~ |
| ~~Guilden Guardian~~ | ~~Shirt~~ | ~~Tunic~~ |
| ~~Corona Australis~~ | ~~Cosmetic Augmentation~~ | ~~Robotic Head~~ |
| ~~One-Man Convoy~~ | ~~Costume Piece~~ | ~~Robotic Head~~ |
| ~~Hanger-On Hood~~ | ~~Hat~~ | ~~Hood~~ |
| ~~Surgical Shroud~~ | ~~Coat~~ | ~~Shroud~~ |
| ~~Zepheniah's Shroud~~ | ~~Mask~~ | ~~Shroud~~ |
| ~~Apparition's Aspect~~ | ~~Mask~~ | ~~Ghost~~ |
| ~~Pyr'O Lantern~~ | ~~Mask~~ | ~~Lantern~~ |
| ~~Pyro in Chinatown~~ | ~~Flair!~~ | ~~Lantern~~ |

**Not yet implemented**

| Item | Previous type | New type |
|---|---|---|
| Minsk Beef | Costume Piece | Horns |
| Ripped Runts | Pants | Torn Pants |
| Abominable Snow Pants | Costume Piece | Pants |
| Terrier Trousers | Costume Piece | Pants |
| Wrap Batter | Costume Piece | Hat |
| HellHunter's Headpiece | Costume Piece | Hat |
| Spooky Head Bounders | Hat | Headband |
| Cozy Catchers | Hat | Headband |
| Holy Hunter | Costume Piece | Hat |
| The Nabler | Mask | Robotic Head |
| Mined Mine | Hat | Headache |
| Esprit De Corps | Jacket | Suit|
| Honcho's Headgear | Hat | Headgear |



## 1.B. Reverts or edits of previously implemented tags.

| Item | Previous type | New type |
|---|---|---|
| Aloha Apparel | Shirt | Apparel |
| B-Ankh! | Wrap | Bandages |
| Bunnyhopper's Ballistics Vest | Cosmetic Armor | Vest |


**Reasoning:** 
B-Ankh!'s "wrap" item type translated poorly outside of English, so this was changed to Bandages.
Bunnyhopper's Ballistics Vest and Aloha Apparel were reverted to be consistent with their item name.

## 1.B. Suggestions for New Types

### Welding Mask
- Hotrod
- Heat Shield

**Reasoning:** "Shield" translates poorly in this context in other languages.

### Mounts
- Carry-Van
- Grounded Flyboy
- Hovering Hotshot
- Final Frontier Freighter
- Aerobatics Demonstrator
- War Blunder
- Rolfe Copter
- Pony Express

### Mammal Head
- Grease Monkey
- Poopy Doe
- Kathman Hairdo
- Marsupial Muzzle

### Reptile Head
- Remorseless Raptor
- Dell in the Shell
- Crocodile Mundee

### Fish Head

### Bug Head
- Six-Eyed Specs
- Buzz Killer


## 2. Item Type Formatting Fixes

Added the missing `#` prefix to the item-type localization key for:

- ~~The Teufort Tooth Kicker~~
- ~~The Texas Half-Pants~~
- ~~The Lacking Moral Fiber Mask~~
- ~~The Menpo~~
- ~~The K-9 Mane~~
- ~~The Foppish Physician~~
- ~~The Distinguished Rogue~~
- ~~Der Wintermantel~~
- ~~Doc's Holiday~~
- ~~The Lonesome Loafers~~
- ~~The Danger~~
- ~~The King of Scotland Cape~~

**Implemented!**

## 3. Backpack UI Sounds

| Item / definition | Pickup sound | Drop sound |
|---|---|---|
| Heavy's Fists | `ui/item_boxing_gloves_pickup.wav` | Unchanged |
| The Neon Annihilator | `ui/item_metal_weapon_pickup.wav` | `ui/item_metal_weapon_drop.wav` |
| Halloween Unfilled Spellbook | `ui/item_hat_pickup.wav` | `ui/item_hat_drop.wav` |
| Spellbook | `ui/item_paper_pickup.wav` | `ui/item_paper_pickup.wav` |
| Duck Badge | `ui/item_mtp_pickup.wav` | `ui/item_mtp_drop.wav` |
| The Hot Hand | `ui/item_rubber_pickup.wav` | `ui/item_hat_drop.wav` |
| Halloween Contract Package | `ui/item_pack_pickup.wav` | `ui/item_pack_drop.wav` |
| Secret Diary | `ui/item_metal_tiny_pickup.wav` | `ui/item_metal_tiny_drop.wav` |
| Gnome Dome | `ui/item_cardboard_pickup.wav` | `ui/item_cardboard_drop.wav` |
| Cadaver's Cranium | `ui/item_gooey_pickup.wav` | `ui/item_gooey_pickup.wav` |
| The Make Ogre | `ui/item_gooey_pickup.wav` | `ui/item_gooey_pickup.wav` |

## 4. Bodygroup Support

| Item | Bodygroup |
|---|---|
| Hot Hand | righthand |
| Abhorrent Appendages | righthand |
