All furnaces in the mod use their own fuel list, separate from vanilla burn times. Each fuel has a burn time, the
temperature it can reach and how fast it heats.

> Datapacks can change the list on NeoForge, and on Forge and Fabric 1.20.1 and 26.3 from version 0.3.1. On Forge and
> Fabric 1.21.1, 26.1.2 and 26.2 the list is built into the mod.

## File

`data/mazusfurnaces/data_maps/item/kiln_fuels.json`

Your file is merged with the built-in one: add only the fuels you want to add or change.

```json
{
  "values": {
    "mymod:coke": { "burn_time": 3200, "max_temperature": 1400, "heat_rate": 1.5 },
    "#c:storage_blocks/coke": { "burn_time": 32000, "max_temperature": 1400, "heat_rate": 1.5 }
  },
  "remove": [ "minecraft:bamboo" ]
}
```

Keys are item ids or item tags (`#namespace:tag`).

## Fields

**Required:**
- **burn_time:** ticks one item burns. Charge furnaces burn a share of it: Bloomery 75%, Iron Furnace 50%,
  Nether Forge 100%.
- **max_temperature:** the hottest (°C) this fuel can get a furnace. It also decides which furnaces accept the fuel;
  see [Furnaces](Furnaces#accepted-fuels).

**Optional:**
- **heat_rate:** multiplies how fast the furnace heats up. Default `1`.

**File options:**
- **remove:** items or tags to take out of the list.
- **replace:** `true` discards the built-in list and every pack loaded before yours. Default `false`.

## Built-in fuels

| Fuel | Max temperature | Heat rate |
|---|---|---|
| Sticks, saplings, leaves, grass, wooden tools and other light fuel | 700 °C | 0.75 |
| Logs, planks, wooden slabs and stairs | 950 °C | 0.85 |
| Charcoal | 1100 °C | 1 |
| Coal, block of coal | 1200 °C | 1.25 |
| Magma block | 1300 °C | 1.25 |
| Lava bucket | 1600 °C | 1.5 |
| Blaze rod | 1800 °C | 2 |

The full list is in the mod jar, at the path above.

## KubeJS

Put the same file in `kubejs/data/mazusfurnaces/data_maps/item/kiln_fuels.json`.
