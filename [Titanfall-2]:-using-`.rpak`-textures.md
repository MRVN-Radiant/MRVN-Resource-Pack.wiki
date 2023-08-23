> This guide is based on tips & tricks from cat_or_not & baklojan in the Northstar Discord

Titanfall 2 throws out `.vmt` & `.vtf` and replaces them with PBR materials stored in `.rpak`  
While you can still use `.vmt` & `.vtf`, you'll need `.rpak` materials to get lighting.  

To borrow textures from another map, you'll need to alias it's rpak:

`paks/rpak.json`
```json
{
    "Aliases": {
      "mp_custom_map.rpak": "sp_crashsite.rpak"
    }
}
```

Setting the `textures/` up for [MRVN-Radiant](https://github.com/MRVN-Radiant/MRVN-Radiant) will require [LegionPlus](https://github.com/r-ex/LegionPlus/releases/latest)  
You'll need to enable the `Show Full Asset Paths` setting & copy materials to the full path inside `textures/`  
Grab a copy of the `_col` map & rename it to match the material name  
Make sure the material is in the correct folder (most map textures are in a subfolder of `world/`)


## Mod Layout
```
my.custom_maps
├── mod
│   └── maps
│       ├── mp_custom_map.bsp
│       └── mp_custom_map_spawn.ent
├── mod.json
└── paks
    └── rpak.json
```

## MRVN Layout
```
Titanfall2
├── maps
│   ├── mp_custom_map.bsp
│   ├── mp_custom_map_spawn.ent
│   └── mp_custom_map.map
└── textures
    └── world
        ├── dev
        │   ├── dev_blue_512.tga
        │   ├── dev_green_512.tga
        │   ├── dev_grey_512.tga
        │   ├── dev_ground_512.tga
        │   ├── dev_orange_512.tga
        │   └── dev_white_512.tga
        └── s2s
            └── s2s_asphalt_02.png
```
