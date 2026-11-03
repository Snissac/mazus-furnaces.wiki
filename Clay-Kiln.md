# Clay Kiln

A brick dome with a chimney. The draft feeds the fire and the thick walls hold the heat, enough to fire stone, glass and
glazed ceramics. Fired too hot, the clay starts to crack.

![A burning Clay Kiln](images/clay-lit.gif)

| | |
|---|---|
| **Size** | 1 × 2 blocks (1 wide, 2 tall) |
| **Max temperature** | 1200 °C (1800 °C with Obsidian Lining) |
| **Heats / cools** | 1 °C per tick / 0.5 °C per tick (0.4 lined) |
| **Fuels** | Any, but the hot ones crack it unless it's lined |
| **Special** | Upgrade slot for the [Obsidian Lining](#obsidian-lining) |

## How to build it

![Clay Kiln recipe](images/craft-clay_kiln.png)

The recipe takes 6 brick blocks. Furnaces in villages and other structures become Clay Kilns too, so keep an eye out.

## How to use it

Input goes on top and fuel on the bottom, just like the [Pit Kiln](Pit-Kiln). The thermometer on the Heating tab shows
the kiln climbing up to the fire's temperature.

![The Heating tab, with the temperature rising](images/clay-heat.gif)

Open the Recipes tab to see what it makes:

![The Recipes tab](images/gui-clay-recipes.png)

## Cracks

Above its limit, the kiln **keeps burning but starts to crack**. The further over the limit, the faster it wears out. If
the wear reaches the maximum, the kiln crumbles.

![Cracks growing on the Clay Kiln](images/clay-cracks.gif)

| Do this | And this happens |
|---|---|
| ![](images/icon-water_bucket.png) Put a **water bucket** in the fuel slot | The fire goes out at once and you get the empty bucket back. |
| ![](images/icon-clay_ball.png) Right-click the kiln with a **clay ball** | Repairs 2% of the cracks per ball. |
| ![](images/icon-obsidian_lining.png) Install an **Obsidian Lining** | The limit goes up to 1800 °C, so it stops overheating. |

The temperatures to watch: magma blocks (1300 °C), lava (1600 °C) and blaze rods (1800 °C) all overheat an unlined kiln.
Coal, at 1200 °C, is the hottest safe fuel.

A kiln broken above 1200 °C, or with cracks at 50% or more, shatters into 4 to 10 bricks instead of dropping itself.
Otherwise it keeps its cracks when you pick it up.

## Obsidian Lining

![Obsidian Lining recipe](images/craft-obsidian_lining.png)

Goes in the upgrade slot of the Clay Kiln and the [Iron Furnace](Iron-Furnace). It raises the limit to 1800 °C.

## What it makes

| | |
|---|---|
| ![Smooth stone](images/kiln-smooth_stone.png) | ![Stone](images/kiln-stone.png) |
| ![Glass](images/kiln-glass.png) | ![Charcoal](images/kiln-charcoal.png) |
| ![Glazed terracotta](images/kiln-white_glazed_terracotta.png) | ![Sulfur powder](images/kiln-sulfur_powder.png) |

See every recipe in [Firing Recipes](Firing-Recipes). The next step is the [Bloomery](Bloomery).

## Smoker

With the vanilla furnace removed, the smoker is crafted around a Clay Kiln:

![Smoker recipe](images/craft-smoker_from_clay_kiln.png)
