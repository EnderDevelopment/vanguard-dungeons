# Vanguard Dungeons — Minecraft Bedrock Add-on

Vanguard Dungeons is a Minecraft Bedrock Edition add-on that recreates the Vanguard from Minecraft Dungeons as a fully custom hostile mob. The add-on implements a bulky armored illager knight entity with a custom 3D model, animations, charge behavior, natural night spawning, loot drops, and a spawn egg, packaged as a behavior pack and resource pack pair for modern Bedrock versions.

## Install

1. Build or package the project into a `.mcaddon` file containing `Vanguard_BP` (behavior pack) and `Vanguard_RP` (resource pack).
2. Open the `.mcaddon` file on any device running Minecraft Bedrock Edition — Minecraft imports both packs automatically.
3. Create or edit a world and activate both **Vanguard BP** and **Vanguard RP** in the world's resource/behavior pack settings.
4. Enable the "Holiday Creator Features" experimental toggle if your game version requires it for custom entities.
5. Important: add the texture file manually. `Vanguard_RP/textures/entity/vanguard.png` is not included (PNG textures cannot be generated as text files). Use a 64x64 texture mapped to the UVs in `vanguard.geo.json`, or copy and repaint the vanilla `vindicator.png`. Without it the model shows the missing-texture checkerboard.

## Use

1. In a world with both packs active, run `/summon enderdev:vanguard` to spawn a Vanguard at your position, or use the spawn egg from the creative inventory.
2. Vanguards also spawn naturally on the surface of overworld biomes at night (weight 40, herds of 1–2, max 2 on the surface).
3. The Vanguard targets players, villagers, wandering traders and iron golems within 24 blocks and attacks with a heavy melee strike (9 base damage, 14 during charge).
4. Trigger the charge state via entity events: `/event entity @e[type=enderdev:vanguard] enderdev:start_charge` boosts speed and damage; `enderdev:stop_charge` reverts it.
5. Defeated Vanguards drop 0–2 iron ingots and sometimes a damaged iron axe.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/918e8473-b60b-4fa9-b609-745d53d39ff1?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=918e8473-b60b-4fa9-b609-745d53d39ff1
