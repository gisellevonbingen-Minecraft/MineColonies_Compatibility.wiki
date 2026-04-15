# Overview

Integrates tool systems with individual systems.<br>
Blacksmith can repair them. [Link](Blacksmith-‐-Repair-Item)

# Supported Mods

|Number|Mod Name|Items|
|-:|-|-| 
|1|[Silent Gear](Tool-System-Item#silent-gear)|All tools, armors|
|2|[Tinkers Construct](Tool-System#tinkers-construct)|All tools, armors|

# Tool Level Tweak

Moded tool's level be define automatically by Tool's materials.

<img width="395" height="195" alt="image" src="https://github.com/user-attachments/assets/2ed0a28a-b6a8-4930-a7b3-7b5caad5ee96" />

<img width="368" height="355" alt="image" src="https://github.com/user-attachments/assets/833ab360-184c-48f0-8f11-598d3f00d641" />

![image](https://github.com/user-attachments/assets/99b56b76-570e-4951-a8f4-436b4b49ff63)

# Mods Guide

## Silent Gear

### Tool Supports

|MineColonies<br>Tool Type|Silent Gear's<br>Tool Type|
|-|-|
|Axe|Axe<br>Paxel|
|Bow|Bow<br>Sling|
|Crossbow|Crossbow|
|Fishing Rod|Fishing Rod|
|Hoe|Hoe<br>Mattock|
|Pickaxe|Pickaxe<br>Paxel<br>Hammer|
|Shears|Shears|
|Shield|Shield|
|Shovel|Shovel<br>Excavator|
|Sword|Sword<br>Katana<br>dagger|

|Compatibility<br>Tool Type|Silent Gear's<br>Tool Type|
|-|-|
|Knife|Dagger|

## Tinkers Construct

### Tool Supports

|MineColonies<br>Tool Type|Tinker's<br>Tool Type|
|-|-|
|Axe|Hand Axe<br>Broad Axe|
|Bow|Long Bow|
|Crossbow|Crossbow<br>War Pick|
|Hoe|Kama|
|Pickaxe|Pickaxe<br>Sledge Hammer<br>Vein Hammer|
|Shears|Kama|
|Shield|Shield<br>Battle Sign|
|Shovel|Pickadze<br>Excavator|
|Sword|Sword<br>Cleaver<br>Dagger|

### Tinkers' Levelling Addon Supported

When citizen uses tool, tool will gain xp and can level up.

# Custom ToolType

Please see first: https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/wiki/Custom-ToolType

Custom ToolType's `defaultLevel` and `autoLevelType` should be -1, none(or skip both).<br>
And then give Custom ToolType tags to Tinkers Construct items via KubeJS or DataPack.

Do not chagne `defaultLevel` and `autoLevelType` even if you want add other items to that ToolType, <br>
Please give Custom ToolType/Level tags to that items via KubeJS or DataPack.<br>
https://github.com/gisellevonbingen-Minecraft/MineColonies_Tweaks/wiki/Tool-Level-Tags

## Example

### 1. Config
1.19.2: `config/minecolonies_tweaks-common.toml`
```toml
[tools]
	customTypes = ["{\"name\": \"plating_hammer\"}"]
```
1.20.1: `config/minecolonies_tweaks-custom_tools.json`
```json
[
	{
		"name": "plating_hammer"
	}
]

```

### 2. Give a Tag
`kubejs/server_scripts/example.js`
```js
ServerEvents.tags("item", event => {
	event.add("minecolonies_tweaks:custom_tools/plating_hammer", "tconstruct:sledge_hammer");
});
```
OR<br>
`data/minecolonies_tweaks/custom_tools/plating_hammer.json`
```json
{
	"values": [
		"tconstruct:sledge_hammer"
	]
}
```

## 3. Result

![image](https://github.com/user-attachments/assets/4e5fb040-bf17-447d-88ce-893813bf7ae7)
