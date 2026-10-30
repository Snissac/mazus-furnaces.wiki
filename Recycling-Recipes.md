`mazusfurnaces:recycling` melts metal tools and armor in a charge furnace and gives back metal based on the durability
left.

## Template

```json
{
  "type": "mazusfurnaces:recycling",
  "furnace": "bloomery",
  "pieces": [
    { "ingredient": { "item": "minecraft:iron_pickaxe" }, "units": 27 },
    { "ingredient": { "item": "minecraft:iron_helmet" }, "units": 45 }
  ],
  "ingot": { "id": "minecraft:iron_ingot" },
  "nugget": { "id": "minecraft:iron_nugget" },
  "experience": 0.1,
  "cookingtime": 240,
  "min_temperature": 1100
}
```

## Fields

**Required:**
- **furnace:** `bloomery`, `iron_furnace` or `nether_forge`.
- **pieces:** the items to melt, each with its `ingredient` and its cost in `units` (nuggets; 9 units = 1 ingot).
- **ingot:** the ingot that comes out.
- **nugget:** the nugget that comes out.

**Optional:**
- **min_temperature:** the furnace must be at least this hot (°C). Default `0`.
- **cookingtime:** ticks per piece. Default `200`.
- **experience:** experience per piece. Default `0`.

## How it works

- The piece gives back `units × durability left ÷ max durability`, rounded down. Whole ingots go to the output and the
  rest goes out as nuggets in the byproduct slot; when there isn't a whole ingot, the nuggets go to the output.
- Pieces without durability (a bucket, horse armor) give back all their units.
- A nearly broken piece can give nothing.
- One piece melts per batch. Recycling recipes don't show in the furnace's recipe panel; they show in JEI.
- Use one recipe per metal and per furnace. The built-in ones are in `recipe/<furnace>/recycle_iron.json` and
  `recycle_gold.json`.

## KubeJS

```js
ServerEvents.recipes(event => {
  ['bloomery', 'iron_furnace', 'nether_forge'].forEach(furnace => {
    event.custom({
      type: 'mazusfurnaces:recycling',
      furnace: furnace,
      pieces: [
        { ingredient: { item: 'mymod:steel_pickaxe' }, units: 27 },
        { ingredient: { item: 'mymod:steel_sword' }, units: 18 }
      ],
      ingot: { id: 'mymod:steel_ingot' },
      nugget: { id: 'mymod:steel_nugget' },
      cookingtime: 240,
      min_temperature: 1300
    })
  })
})
```
