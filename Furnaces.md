Reference numbers for writing recipes and fuels. These are the defaults; from version 0.4.0 a modpack can change them
in the [furnace config](#furnace-config).

## Temperatures

| Furnace | Recipe type | Max temperature | Heats | Cools |
|---|---|---|---|---|
| Pit Kiln | `mazusfurnaces:kiln` | 700 °C | 1 °C/tick | 1 °C/tick |
| Clay Kiln | `mazusfurnaces:kiln` | 1200 °C | 1 °C/tick | 0.5 °C/tick |
| Clay Kiln with Obsidian Lining | `mazusfurnaces:kiln` | 1800 °C | 1 °C/tick | 0.4 °C/tick |
| Bloomery | `mazusfurnaces:bloomery` | 1300 °C | 1 °C/tick | 0.2 °C/tick |
| Iron Furnace | `mazusfurnaces:iron_furnace` | 1400 °C | 1.5 °C/tick | 0.4 °C/tick |
| Iron Furnace with Obsidian Lining | `mazusfurnaces:iron_furnace` | 1800 °C | 1.5 °C/tick | 0.4 °C/tick |
| Nether Forge | `mazusfurnaces:nether_forge` | 2000 °C | 1 °C/tick | 0.3 °C/tick |

A furnace heats toward the fuel's `max_temperature`, never past its own maximum. Heating speed is multiplied by the
fuel's `heat_rate`. The Iron Furnace's built-in bellows add 200 °C to the fuel's temperature.

## Accepted fuels

Which fuels each furnace takes, by the fuel's `max_temperature`:

| Furnace | Fuel max temperature |
|---|---|
| Pit Kiln | up to 700 °C |
| Clay Kiln | any |
| Bloomery | 900 to 1200 °C |
| Iron Furnace | 900 to 1200 °C |
| Iron Furnace with Obsidian Lining | 900 °C or more |
| Nether Forge | 1500 °C or more |

A Clay Kiln without the lining burns fuels above 1200 °C, but it overheats and cracks.

## Tags

| Tag | Use |
|---|---|
| `mazusfurnaces:furnace_upgrades` (item) | Items accepted in the upgrade slot of the Clay Kiln and the Iron Furnace |
| `c:relocation_not_supported`, `forge:relocation_not_supported`, `neoforge:relocation_not_supported` (block) | The furnaces are in these tags so Carry On and similar mods can't pick them up |

## Furnace config

From version 0.4.0 (NeoForge 1.21.1, Forge and Fabric 1.20.1, and NeoForge, Forge and Fabric 26.3). The server sends
these values to the players, so the thermometer, the fuel slots and JEI always match the server.

| Loader | File |
|---|---|
| NeoForge | `config/mazusfurnaces-server.toml` |
| Forge | `<world>/serverconfig/mazusfurnaces-server.toml` (one per world) |
| Fabric | `config/mazusfurnaces-server.properties` |

On Forge and NeoForge, a file in `defaultconfigs/` is copied when the config doesn't exist yet: that's how a modpack
ships its values. On Fabric, `/reload` reads the file again.

One section per furnace: `pit_kiln`, `clay_kiln`, `clay_kiln_lined`, `bloomery`, `iron_furnace`,
`iron_furnace_lined` and `nether_forge`.

| Setting | Meaning |
|---|---|
| `maxTemperature` | Highest temperature the furnace reaches (°C) |
| `heatPerTick` | °C per tick while lit, times the fuel's `heat_rate` |
| `coolPerTick` | °C per tick while out |
| `minFuelTemperature` | Only takes fuels whose `max_temperature` is at least this |
| `maxFuelTemperature` | Only takes fuels whose `max_temperature` is at most this (`100000` = no limit) |
| `fuelBurnFactor` | Bloomery, Iron Furnace and Nether Forge: share of each fuel's `burn_time` it lasts there |
| `fuelBonus` | Bloomery, Iron Furnace and Nether Forge: °C added to the fuel's `max_temperature` (the Iron Furnace's bellows) |

```toml
[pit_kiln]
	maxFuelTemperature = 1100

[bloomery]
	maxTemperature = 1400
	heatPerTick = 1.2
```

On Fabric the same keys go as `pit_kiln.maxFuelTemperature=1100`.

The in-game config screen (Mods > Mazu's Furnaces > Config) edits the same values: built in on NeoForge and Forge 26.3,
and with Cloth Config on Forge and Fabric 1.20.1 and Fabric 26.3 (Mod Menu too on Fabric). On Forge and NeoForge the
furnace settings can only be edited there with a single-player world open.

Missing settings keep their defaults. Check your recipes after changing a furnace: a recipe hotter than the furnace's
`maxTemperature` can't be made in it.

## Config

`config/mazusfurnaces-common.toml` (Forge and NeoForge) or `config/mazusfurnaces-common.properties` (Fabric):

- **removeVanillaFurnace** (default `true`): removes the vanilla furnace recipe and turns furnaces in villages and
  other structures into Clay Kilns. The blast furnace and the furnace minecart are removed too, and the smoker is crafted with a Clay Kiln.
- **removeVanillaNetheriteIngot** (default `true`): removes the crafting table recipe for the netherite ingot, which is
  then made in the Nether Forge.
- **generateRecipes** (default `true`): turns other mods' furnace and blast furnace recipes, and all food recipes, into
  recipes of these furnaces, so modded items cook without a compatibility patch. Ingots and nuggets: Bloomery (1 into 1),
  Iron Furnace and Nether Forge (3 into 4 from raw ore or ore blocks, 1 into 1 otherwise), at 1100 °C. Ores that give
  something else: kilns at 900 °C. Food: Clay Kiln at 200 °C. Everything else: Pit Kiln and Clay Kiln at 600 °C. Skipped: Mazu's own recipes, vanilla recipes that are not
  food, tools and armor, inputs that are already ingots or nuggets, raw ore blocks, and items that already have a recipe in that furnace. Generated recipes have ids
  `mazusfurnaces:generated/<furnace>/<namespace>/<path>` and are not in any datapack, so turn this off to replace them
  with your own. From version 0.4.1, a recipe from another mod that fails while it is read is skipped and logged as a
  warning (`skipped recipe <id> when generating recipes`), so one broken recipe no longer stops the furnaces.

Both need a world restart.

## Client config

`config/mazusfurnaces-client.toml` (Forge and NeoForge) or `config/mazusfurnaces-client.properties` (Fabric), per player:

- **temperatureUnit**: `CELSIUS` or `FAHRENHEIT`.
- **showOutputPreview** (default `true`): shows what a batch will make, faded, in the output slots.
- **artisticScreens** (default `true`): each furnace screen drawn in its own materials. Off: the plain gray screens.
