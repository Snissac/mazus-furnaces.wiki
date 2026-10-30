`mazusfurnaces:kiln` recipes run in the Pit Kiln and the Clay Kiln. They work like vanilla smelting, plus a minimum
temperature.

## Template

```json
{
  "type": "mazusfurnaces:kiln",
  "category": "misc",
  "kiln": "pit_kiln",
  "ingredient": { "tag": "minecraft:logs_that_burn" },
  "result": { "id": "minecraft:charcoal", "count": 4 },
  "experience": 0.4,
  "cookingtime": 600,
  "min_temperature": 400,
  "chance": 1.0
}
```

## Fields

**Required:**
- **ingredient:** the item that goes in. See [item and ingredient format](Home#item-and-ingredient-format).
- **result:** the item that comes out, with an optional `count`.

**Optional:**
- **min_temperature:** the kiln must be at least this hot (°C) for the recipe to progress. Default `0`.
- **cookingtime:** ticks at the minimum temperature. Default `300`.
- **kiln:** limits the recipe to one kiln: `pit_kiln` or `clay_kiln`. Without it, the recipe works in both.
- **chance:** chance (`0` to `1`) of getting the result for each item; the item is used up either way. Default `1`.
- **experience:** experience per item. Default `0`.
- **category**, **group:** same as vanilla smelting.

## How it works

- Below `min_temperature`, the recipe stops and loses its progress.
- Above it, the recipe gets faster: 1x at the minimum, up to 2x at the kiln's maximum temperature.
- The Pit Kiln never goes above 700 °C, so recipes above that only work in the Clay Kiln.
  See [Furnaces](Furnaces) for the limits of each kiln.

## KubeJS

```js
ServerEvents.recipes(event => {
  event.custom({
    type: 'mazusfurnaces:kiln',
    ingredient: { item: 'minecraft:sand' },
    result: { id: 'minecraft:glass' },
    cookingtime: 300,
    min_temperature: 700
  })
})
```
