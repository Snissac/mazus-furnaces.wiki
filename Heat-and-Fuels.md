A furnace heats up while the fuel burns and cools down when the fire goes out. It climbs toward the temperature of the
fuel, but never past its own limit. The exception is the unlined [Clay Kiln](Clay-Kiln#cracks), which goes over and cracks.

![The temperature rising on the Heating tab](images/clay-heat.gif)

## Fuels

| | Fuel | Reaches | Burns for | Heating speed |
|---|---|---|---|---|
| <img src="images/icon-stick.png" alt="" width="32"> | Sticks, bowls, saplings | 700 °C | 5 s | ×0.75 |
| | Wooden tools | 700 °C | 10 s | ×0.75 |
| | Leaves, grass and similar plants | 700 °C | 2 to 3 s | ×0.75 |
| | Hay bale | 700 °C | 27 s | ×0.75 |
| <img src="images/icon-oak_planks.png" alt="" width="32"> | Logs, planks, wooden stairs | 950 °C | 15 s | ×0.85 |
| | Wooden slabs | 950 °C | 7.5 s | ×0.85 |
| <img src="images/icon-charcoal.png" alt="" width="32"> | Charcoal | 1100 °C | 80 s | ×1 |
| <img src="images/icon-coal.png" alt="" width="32"> | Coal | 1200 °C | 80 s | ×1.25 |
| | Block of coal | 1200 °C | 800 s | ×1.25 |
| <img src="images/icon-magma_block.png" alt="" width="32"> | Magma block | 1300 °C | 40 s | ×1.25 |
| <img src="images/icon-lava_bucket.png" alt="" width="32"> | Lava bucket | 1600 °C | 1000 s | ×1.5 |
| <img src="images/icon-blaze_rod.png" alt="" width="32"> | Blaze rod | 1800 °C | 120 s | ×2 |

## Which furnace takes what

| Fuel | Pit Kiln | Clay Kiln | Clay Kiln lined | Bloomery | Iron Furnace | Iron Furnace lined | Nether Forge |
|---|---|---|---|---|---|---|---|
| Sticks and plants | ✔ | ✔ | ✔ | | | | |
| Logs and planks | | ✔ | ✔ | ✔ | ✔ | ✔ | |
| Charcoal | | ✔ | ✔ | ✔ | ✔ | ✔ | |
| Coal | | ✔ | ✔ | ✔ | ✔ | ✔ | |
| Magma block | | ⚠ | ✔ | | | ✔ | |
| Lava bucket | | ⚠ | ✔ | | | ✔ | ✔ |
| Blaze rod | | ⚠ | ✔ | | | ✔ | ✔ |

⚠ It burns, but [cracks the kiln](Clay-Kiln#cracks).

## How fast is it?

**Pit Kiln and Clay Kiln:** the hotter the kiln, the faster it fires. A recipe runs at normal speed at its minimum
temperature and at double speed when the kiln reaches its limit.

**Bloomery, Iron Furnace and Nether Forge:** each batch takes a fixed time. A hotter fire only reaches the minimum
sooner.

## How long does the fuel last?

The Pit Kiln, the Clay Kiln and the Nether Forge burn fuel for its full time. The Bloomery only gets 75% of it, and the
Iron Furnace 50%.

The Heating tab of the Bloomery, the Iron Furnace and the Nether Forge shows how many batches you get per fuel.

## Modpacks

These are the defaults. Modpacks can change the fuels with a datapack ([Kiln fuels](Kiln-Fuels)), and each
furnace's limit, heating speed and fuel use in the config ([Furnaces](Furnaces#furnace-config)).

## Showing °F

Temperatures can be shown in Fahrenheit: change it in the mod's client config.
