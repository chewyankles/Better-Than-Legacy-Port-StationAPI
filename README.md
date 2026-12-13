# Better Than Legacy! (StationAPI)

An unofficial port of [Better Than Legacy!](https://github.com/UselessSolutions/BTA_Babric_LegacyUI) by **Useless**, from Better Than Adventure to Minecraft Beta 1.7.3 with StationAPI. It brings Legacy Console style crafting, inventory and HUD to the vanilla game.

Please report problems with this port here, not to the original author.

## Features

- Legacy Console crafting screen with seven tabs, for both the crafting table and the inventory
- Legacy Console inventory, with room for Accessory API slots
- Raised hotbar with an adjustable height
- Paper doll while crouching
- Console style menu sounds
- Optional Legacy Console tooltips, and coordinates on maps

Content that only exists in Better Than Adventure, controller support and the title screen panorama are not included.

## Requirements

- Minecraft Beta 1.7.3 with Babric
- Java 17 or newer
- [StationAPI](https://github.com/ModificationStation/StationAPI)
- Mod Menu Babric (optional), to change the settings in game. Without it, edit `config/legacyui.properties`.

## Building

Install JDK 21 and run `gradlew build`. The mod appears in `build/libs`.

## Credits

- **Useless** ([UselessSolutions](https://github.com/UselessSolutions)): the original mod, its design and its textures
- **PedroThePanda64**: the Better Than Legacy logo

`libs/modmenu-1.1.0.jar` is Mod Menu Babric, by DanyGames2014 and the Mod Menu contributors, under the MIT licence. It is only used for compiling and is not included in the mod.

## Licence

The original mod is released under [CC0 1.0](LICENSE), and so is the code of this port. The menu sounds and the warning icon did not come from the original mod and are not offered under CC0 here.

Not affiliated with or endorsed by Mojang, Microsoft or the original author.
