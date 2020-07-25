While attempting to create mods for Minecraft, I found a lack of comprehensive documentation online to help the beginner. The resources available provide some information but are still lacking to assist the beginner in building their firs item, entity, etc.  This wiki will contain documentation and links to help the beginner get started creating mods.

# Scope
- **Bedrock Edition** - this documentation only applies to the bedrock edition of Minecraft

# References
There is a lot online about Minecraft add-ons. This list are a few of the sites I have found to be helpful.

- [Official Minecraft Add-on](https://minecraft.gamepedia.com/Add-on)
  - Official Minecraft documentation for Bedrock Add-ons
- [Minecraft.net Addons](https://www.minecraft.net/en-us/addons/)
  - Contains sample add-ons (to see the files/code, rename the downloaded file extension to .zip)
  - Vanilla Behavior and Resource Packs (good for reference but I found these to be incomplete)
- [Bedrock Dev](https://bedrock.dev/)
  - Unofficial Minecraft Bedrock Edition documentation

# Folder/File Overview

## Behavior Pack
Behavior packs define how an object (entity, item) acts within the game. Possible files/folders include:

- items
  - item.json
- recipes
  - item.json
- [manifest.json](behavior_manifest)
- [pack_icon.png](packicon)

## Resource Pack
Resource packs define the appearance of objects (entity, item, etc.). Possible files/folders include:

- animations
  - [entity.animation.json](resource_animation)
- entity
  - [entity.entity.json](resource_entity)
- items
  - item.json
- models
  - entity
    - [models > entity > entity.geo.json](resource_models_entity_geo)
- texts
  - en_US.lang
- textures
  - entity
    - [entity.png](resource_textures_entity)
  - items
    - item.png
  - item_texture.json
- items_offset_client.json
- [manifest.json](resource_manifest)
- [pack_icon.png](packicon)

# File Requirements by Object Type

## Entity
Minecraft examples: creeper, chicken, wolf, sheep, cow

**Behavior Pack**
| File | Description |
| --- | --- |
| [manifest.json](behavior_manifest) | Behavior pack definition file |
| [pack_icon.png](packicon) | Image displayed in Minecraft for the pack |

**Resource Pack**
| File | Description |
| --- | --- |
| [animations > entity.animation.json](resource_animation) | Defines any animations (e.g. walking) for the entity |
| [entity > entity.entity.json](resource_entity) | Definition file of entity |
| [models > entity > entity.geo.json](resource_models_entity_geo) | Defines the physical appearance of the entity (use Blockbench) |
| [textures > entity > entity.png](resource_textures_entity) | Texture image map for the entity (use Blockbench) |
| [manifest.json](resource_manifest) | Resource pack definition file |
| [pack_icon.png](packicon) | Image displayed in Minecraft for the pack |

## Items
Minecraft examples: food (apple, carrot)

**Behavior Pack**
| File | Description |
| --- | --- |
| items > item.json | Defines the item and behavior components |
| recipes > item.json | Defines how the item is made |
| [manifest.json](behavior_manifest) | Behavior pack definition file |
| [pack_icon.png](packicon) | Image displayed in Minecraft for the pack |

**Resource Pack**
| File | Description |
| --- | --- |
| items > item.json | Defines the item and design components |
| texts > en_US.lang | Language files used for how objects are named and described in the game |
| textures > items > item.png | 16x16 pixel image of what the item should look like in-game |
| textures > item_texture.json | Ties the texture image file with the name of the item |
| items_offset_client.json | How objects should be offset in relation to the item (e.g. the tilt of the hand when eating a carrot ) |
| [manifest.json](resource_manifest) | Resource pack definition file |
| [pack_icon.png](packicon) | Image displayed in Minecraft for the pack |
