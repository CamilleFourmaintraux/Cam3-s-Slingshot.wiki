# Cam3's Slingshot
 
**A slingshot that works like a bow, but fires anything.**
 
Pebbles, cobblestone, an anvil, a stack of bread, your spare iron sword... If it is in your inventory, it is ammo. Draw the slingshot like a bow, aim and release. The item flies, hits whatever is in the way, then drops to the ground so you can pick it up and fire it again.
 
It deals less damage than a bow, but you never run out of ammo.
 
---
 
## Features
 
- **Draws like a bow.** Hold right click to draw. Shot power builds over one second with the same curve as the bow, the view zooms in slightly, and the slingshot is pulled back in three animated stages. Very short taps are cancelled, just like the bow.
- **Fires any item.** Blocks, tools, food, potions... Every item has a weight that sets its damage.
- **Bundles work as quivers.** If the ammo is a bundle with items in it, the slingshot fires one of those items instead of the bundle.
- **Throwables keep their effect.** Snowballs, eggs, ender pearls, splash and lingering potions, bottles o' enchanting and wind charges work as if thrown by hand, only faster and farther.
- **Five new enchantments**, plus Power, Punch, Flame, Unbreaking and Mending.
- **Ammo marker.** A small icon next to the crosshair shows what you are about to fire.
- **Configurable.** In game with Mod Menu and Cloth Config, or through a JSON file.
## Requirements
 
| Mod | |
| --- | --- |
| [Fabric API](https://modrinth.com/mod/fabric-api) | Required |
| [Mod Menu](https://modrinth.com/mod/modmenu) | Optional, for the in-game config screen |
| [Cloth Config](https://modrinth.com/mod/cloth-config) | Optional, for the in-game config screen |
 
Minecraft **1.21.11**, Fabric. The mod must be installed on both the client and the server.
 
---
 
## Crafting
 
```
 String | Leather | String
 Stick  |         | Stick
        |  Stick  |
```
 
The slingshot has 250 durability and is repaired with leather. Modded strings, leathers and wooden rods also work (`#c:strings`, `#c:leathers`, `#c:rods/wooden`). The recipe unlocks when you pick up string or leather.
 
In creative mode, the slingshot and every enchantment book of the mod are in their own **Cam3's Slingshot** tab. The slingshot also appears in the Combat tab, after the crossbow.
 
## Ammo
 
### Where the slingshot finds its ammo
 
Just like a bow looks for arrows, the slingshot checks **your other hand first**, then **your inventory**. Since any item is ammo, the first item found is the one fired.
 
By default the inventory is searched **in reverse**: hotbar slot 9 down to 1, then the inventory from bottom to top. That way the sword in your first hotbar slot stays safe. The bow's order (hotbar 1 to 9, then the inventory from top to bottom) can be selected in the config.
 
The ammo marker next to the crosshair always shows the item that will be fired.
 
### Bundles as quivers
 
A bundle with items in it is never fired itself. One of its items is fired instead, chosen by the config:
 
- **First in, first out** (default): the item that has been in the bundle the longest.
- **Last in, first out**: the item added most recently.
- **Random**: any item, weighted by count. The ammo marker then shows the bundle itself.
An empty bundle is fired like any other item.
 
### Damage
 
Damage is given at full charge and scales down with draw power, like a bow.
 
| Weight | Damage | Default items |
| --- | --- | --- |
| Light | 1 | Every item that is not a block |
| Medium | 2 | Every block |
| Heavy | 3 | Anvils, heavy core, mace, trident, swords, axes, pickaxes, shovels, hoes, spears, and modded tools and weapons |
 
Modded items fall into these categories automatically. Any item can be moved to another weight in the config (item ids or `#tags`) or with the item tags `cam3s_slingshot:slingshot_ammo/heavy`, `/medium` and `/light`. The config wins over the tags.
 
### After the impact
 
The fired item **drops where it lands** and can be picked up again. This can be turned off in the config, in which case fired items are destroyed.
 
Shots also interact with the world like arrows. They ring bells, trigger targets, break decorated pots and chorus flowers, and set TNT off when they are on fire.
 
### Items you can already throw
 
Snowballs, eggs, ender pearls, splash and lingering potions, bottles o' enchanting and wind charges **keep their vanilla effect**. A slingshot simply sends them faster and farther. They also keep their vanilla cooldown, so ender pearls and wind charges cannot be spammed.
 
This can be turned off for all of them at once, or item by item (for example, to keep long-range ender pearls out of your world). Disabled ones are fired as plain items.
 
Arrows, fire charges, fireworks and tridents can't be thrown by hand, so they are always fired as plain items.
 
### Creative mode
 
By default, the slingshot behaves in creative **exactly as in survival**. Fired items leave your inventory and drop, come back or get placed, so you can test it for real. The config can switch it to the bow's creative behavior instead, where ammo is never used up and shots leave nothing behind.
 
With an empty inventory, creative mode fires cobblestone, the way the bow fires arrows you don't have. That cobblestone disappears on impact.
 
---
 
## Enchantments
 
| Enchantment | Max level | Effect |
| --- | --- | --- |
| **Quick Draw** | III | Draws faster: 0.8, 0.6 or 0.4 seconds instead of 1. |
| **Ricochet** | III | The shot bounces off blocks 1, 3 or 5 times, losing speed with each bounce, before it lands. |
| **Kinetic Construction** | I | A fired block is placed where it lands, as if you had placed it yourself. |
| **Retrieval** | I | After hitting something, the item flies back to you, through walls, and returns to your inventory. |
| **Remote Use** | I | Fired weapons hit like a melee attack. Fired tools mine the block they hit. |
 
**Remote Use** in detail:
- **Weapons**: a fired sword, axe or mace deals its own damage instead of the ammo damage, and applies its own enchantments (Sharpness, Smite, Bane of Arthropods, Fire Aspect, Knockback...).
- **Tools**: a fired pickaxe, axe, shovel or hoe breaks the block it hits if it is the right tool for it, with its own enchantments (Silk Touch, Fortune).
- **Durability**: the weapon or tool loses durability as if you had used it.
Kinetic Construction and Retrieval can't be combined. All five can be found at the enchanting table, in loot chests and from librarians.
 
### Vanilla enchantments
 
| Enchantment | Effect on the slingshot |
| --- | --- |
| Power | +1 damage at level I, +0.5 per extra level |
| Punch | Knocks the target back, like on a bow |
| Flame | Sets the shot on fire, like on a bow |
| Unbreaking, Mending | As on any tool |
| Infinity | **Not allowed**: since fired items drop, it would duplicate them |
 
Power, Punch and Flame can each be disallowed in the config.
 
The slingshot enchantments are fully data-driven (`data/cam3s_slingshot/enchantment`), so datapacks can rebalance them.
 
---
 
## Configuration
 
Settings live in `config/cam3s_slingshot.json`. With Mod Menu and Cloth Config installed, they can also be edited in game.
 
On a dedicated server, edit the file and restart the server. The server's settings apply to every player, and each player sees the ammo marker that matches them. Only the ammo marker toggle is a personal, client-side setting.
 
| Setting | Default | Description |
| --- | --- | --- |
| `ammoSearchOrder` | `REVERSE` | Inventory search order after the other hand: `FORWARD` (like the bow) or `REVERSE`. |
| `bundleOrder` | `FIRST_IN` | Item fired from a bundle: `FIRST_IN`, `LAST_IN` or `RANDOM`. |
| `dropAmmoOnImpact` | `true` | Fired items drop where they land. When `false`, they are destroyed. |
| `reallyShootItemsInCreative` | `true` | In creative, fired items leave the inventory and behave as in survival. When `false`, creative works like the bow. |
| `lightDamage` / `mediumDamage` / `heavyDamage` | `1` / `2` / `3` | Damage of each weight at full charge. |
| `heavyItems` / `mediumItems` / `lightItems` | empty | Item ids (`minecraft:anvil`) or tags (`#minecraft:logs`) forced into a weight. |
| `throwableEffects` | `ALL` | `ALL`, `NONE`, or `CUSTOM` to choose item by item below. |
| `snowballs`, `eggs`, `enderPearls`, `splashPotions`, `lingeringPotions`, `experienceBottles`, `windCharges` | `true` | In `CUSTOM` mode, whether that item keeps its vanilla effect. |
| `allowPower` / `allowPunch` / `allowFlame` | `true` | Whether that bow enchantment can go on the slingshot. If disabled later, existing slingshots keep the enchantment, but it has no effect. |
| `showAmmoMarker` | `true` | Shows the ammo marker next to the crosshair. Client-side. |
 
---
 
## Compatibility
 
- **[Auto HUD](https://modrinth.com/mod/autohud)**: the ammo marker is part of the crosshair, so it hides and fades with it. To keep the crosshair visible while holding the slingshot, add `cam3s_slingshot:slingshot` to Auto HUD's "crosshair always visible" list.
- **Modded items**: any modded item can be fired. Modded blocks count as medium, modded tools and weapons as heavy (through the `c` convention tags), and other modded items as light.
- **Claims and protection mods**:
  - Blocks broken by **Remote Use** go through Fabric's block break events, which protection mods listen to.
  - Blocks placed by **Kinetic Construction** respect spawn protection and adventure mode. Fabric has no block placement event, though, so some claim mods may not catch them.
## Good to know
 
- **Looting** on a weapon fired with Remote Use has no effect. Minecraft reads Looting from the item in the killer's hand, which is the slingshot.
- **Remote Use** mining breaks the block in one hit, whatever its hardness, as long as the tool is right for it.
- **Retrieval** brings the item back to your inventory, not into the bundle it came from.
---
 
## Building from source
 
```
./gradlew build
```
 
The jar is written to `build/libs`.
 
## License
 
[MIT](LICENSE). Code and textures by Cam3.
 