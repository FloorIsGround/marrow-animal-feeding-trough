# What the trough does

The reference is [Slexom’s Fabric file 5305053](https://www.curseforge.com/minecraft/mc-mods/animal-feeding-trough/files/5305053) running in Minecraft Java 1.20.1. The port runs in Minecraft Java 26.4.1. The two versions need separate worlds. The comparisons below use observable game behavior and the declarative files listed in [the source record](../NOTICE.md).

## Observed on the reference

| Test | Result |
| --- | --- |
| Place and fill | One inventory slot. A sword shows level 1 and 61 stone show level 4. The surface advances at 1, 16, 32 and 48 items. |
| Automation | A hopper above inserted items. A hopper below removed them. A comparator next to the trough reported slot fullness. The output went from 4 to 7 as a hopper increased wheat from 16 to 31, without changing the hay level. |
| Break | The block and remaining stack dropped. Stored XP was lost in this test. |
| Lone cow | Starting seven blocks from the center, the cow walked to the trough. At the 90-tick sample its feet were 9/16 of a block above the floor, the wheat count had changed from 64 to 63 and `InLove` was 595. |
| Breeding | Two adult cows with four wheat left two wheat, a calf and positive parent cooldowns. A calf, an adult on cooldown, an animal with AI disabled and a pig offered wheat did not eat. |
| Distance | Cows arrived from six and seven blocks away. Longer trials did not establish a reliable cutoff. |
| Experience | An empty trough could collect a nearby orb. A player 4.8 blocks from the center prevented collection. At 4.9 blocks it resumed. In a horizontal boundary test an orb at 1.74 blocks was collected and one at 1.75 was outside. |
| Claim | Sneaking with beef retained stored XP. Sneaking empty-handed cleared the balance and increased total experience by 21. A merged orb with value 7 and count 3 contributed only 7 to the reference balance. |
| Screen | A light 176 × 166 container, centered title, one slot, player inventory and hotbar. A split which exceeds capacity shows a yellow count. Reaching capacity exactly keeps white text. An even split hides the cursor item. |

Two comparators first read one barrel each. Both showed a signal of 1. One barrel was then replaced with a trough. When filled from empty, the trough returned the following signal strengths.

| Stack | Count | Signal |
| --- | --- | --- |
| Wheat | 1, 5, 15, 16, 31, 32, 47, 48, 64 | 1, 2, 4, 4, 7, 8, 11, 11, 15 |
| Snowballs | 1, 8, 16 | 1, 8, 15 |
| Iron pickaxe | 1 | 15 |

The order of updates mattered. Placing a comparator by command after filling the reference trough initially showed zero. Replacing a stack by command within one hay level could leave the previous signal until a neighbor changed. The hopper test above confirmed that normal transfers updated the signal.

The pinned Fabric runs produced no trough configuration file. The port uses fixed behavior. It does not assume options advertised for different releases or loaders.

## Implementation choices

### Animals

Each scan queries one loaded area. The search uses an eight-block horizontal radius and four blocks vertically. These are port choices. Marrow checks breeding food, age and love state against the live entity and item components. The port also skips dead, sitting, disabled-AI and riding animals. Special species may have additional vanilla requirements.

Animals use native navigation. An invitation to walk never spends food. A meal needs feet within 1.25 blocks horizontally and between half a block below and three quarters of a block above the trough base. A collision ray toward the trough must reach it. The server checks the food again, reserves one item and asks the game to put the animal in love. It restores or returns the item if that operation fails. Minecraft chooses the mate, spawns the child and owns cooldowns.

Each scan can feed one adult and request up to two paths. Scans rotate through up to 64 nearby entities, testing at most 16 candidates for food. Only written query entries are read, with a hard cap of 4,096. Crowded pens, competition between troughs and native pathfinding can change which animal arrives first. No chunk tickets or offline catch-up are used.

### Experience

The server watches up to 256 nearby tracked orbs and rechecks them every five running ticks. The collection region and player exclusion region approximate the observed boundaries. The closest eligible trough receives the points after the orb is removed. Orbs carrying other mods’ entity data when first tracked are skipped.

The port deliberately conserves the complete value of merged orbs and returns stored points on break. A value of 7 with count 3 credits 21. A nearby player still gets priority. Use an empty main hand while sneaking to claim the stored total. There is no extra award for mating.

### Storage and the screen

The hopper slot, viewers and feeding code share the same server inventory. On activation and inventory changes the port publishes a comparator output of zero for an empty slot or `1 + floor(14 × count / stack limit)` for an occupied slot. It uses the actual component-dependent stack limit and caps the signal at 15. The server checks the slot sequence before replacing it. The client sends gestures with a session and revision, never a proposed stack. The server verifies the owning screen, generation, position, dimension, reach, permission and current contents. Closing the screen returns carried items to the player. If that fails they become a recoverable drop at the trough.

Each chunk stores checksummed records for its inventories, experience and pending drops. Component patches are saved instead of process-local handles. An interrupted session's saved cursor becomes a recoverable drop without storing a player identity. Replacing the block creates a new instance. Unloading removes its schedule. On reload a stocked trough receives a fresh deadline. The service owns no save data.

The UI uses the runtime's vanilla sprites, labels, tooltips and item renderer. A native gradient dims the world. Corner pixels, some item shading, text rounding and toast layering can differ between versions. Ordinary left and right drags have projected counts while held and through the server response. There is no custom middle-button preview. A preview can fall back to the base icon if its component data exceeds the 256 KiB patch budget. That limit only affects the display. The chunk record budget is just under 16 MiB. An unreadable frame is retried once at a maintenance tick, then left untouched if still unreadable.
