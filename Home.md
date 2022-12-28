# Chopping Block Wiki

![Chopping block](https://i.imgur.com/WfHeuYV.png "Chopping Block Banner")

Simple chopping block mod which adds ability for custom data-driven recipes.

The chopping block functions simply by right clicking your input items onto the chopping block (or via hopper), then right clicking with an axe to chop the logs.
The output items will spawn in the world on top of the chopping block (hopper below will be able to pick them up).

### Axe in Stump
You can place your axe in the chopping block stump by shift left clicking the block with your axe

![Chopping Block with Axe](https://i.imgur.com/eiCpcW4.png "")

## Recipes
Recipes for chopping block are all data-driven json recipes, just like vanilla crafting table recipes.
Recipe format is pretty simple:
```json
{
  "type": "choppingblock:chopping",
  "ingredient": {},
  "result": {},
  "hits": 3,
  "hitSound": "",
  "breakSound": ""
}
```

### Type
Key `type` has to be `choppingblock:chopping`

### Ingredient
Key `ingredient` is an item definition, can be item or tag.  
Item Example:
```json
{
  "item": "minecraft:diamond"
}
```
Tag Example:
```json
{
  "tag": "forge:gems/diamond"
}
```
### Result
Key `result` has to be a specific item definition.
Example:
```json
{
  "item": "minecraft:coal"
}
```

### Hits
Key `hits` is the number of hits required to convert the recipe. Defaults to `3`.

### Hit Sound
Key `hitSound` is a `ResourceLocation` (`<namespace>:<path>`) of the sound that plays when you `hit` the item on the block. Defaults to `minecraft:block.wood.hit`.

### Break Sound
Key `breakSound` is a `ResourceLocation` (`<namespace>:<path>`) of the sound that plays when you do the final `hit` on the item on the block. Defaults to `minecraft:block.wood.break`.

### Default Example
```json
{
  "type": "choppingblock:chopping",
  "ingredient": {
    "tag": "minecraft:oak_logs"
  },
  "result": {
    "item": "minecraft:oak_planks",
    "count": 6
  }
}
```

