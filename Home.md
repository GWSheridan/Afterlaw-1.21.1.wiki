# AFTERLAW

*The world has rules. Teach it new ones.*

AFTERLAW is a Minecraft Java Edition 1.21.1 expansion by GWSheridan. The Plumb Gauge measures gravity and lets you run a powered field experiment.

## Installation

Use Minecraft 1.21.1 with Java 21. Install the same AFTERLAW version on the client and server. The development builds use NeoForge 21.1.268, Forge 52.1.21, or Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1. The repository explains how to build the JARs from source. [Development builds](https://github.com/GWSheridan/Afterlaw-1.21.1#development-builds)

## Your first survey

Collect an amethyst shard to reveal the Plumb Gauge recipe. It also takes two copper ingots, one iron ingot and one stick.

Face an open ledge with a dry landing and use the gauge. It releases a test weight ahead of you. Record one drop of 4 to under 8 blocks and another of 8 blocks or more. The default maximum range is 24 blocks. Your readings appear in the action bar above the hotbar. Use `/afterlaw survey` to check your saved readings. Completing both readings earns **The Observer** and shows an advancement toast.

## Gravity field experiment

Stand on a block of amethyst beside an open ledge. Put a redstone block against a face of the amethyst and leave the drop path clear. The Plumb Gauge takes a longer time reading from that platform because the field slows its test weight. Place an iron block directly beneath the amethyst and repeat from the same height to measure the grounded platform.

The gauge takes a snapshot of the platform when the weight is released. Readings go to the action bar. Use `/afterlaw survey field` to review your field samples. Complete The Observer and measure a field drop of at least four blocks to earn **Field Calibration**.

The server keeps each player's baseline and field readings separately in the world save. Operators can run `/afterlaw settings` to view the current limits or adjust them with `/afterlaw settings range <blocks>` and `/afterlaw settings probes <count>`.

Data packs can customise the platform, emitter and grounding materials using the block tags `afterlaw:gravity_couplers`, `afterlaw:gravity_power_sources` and `afterlaw:gravity_shields`. Each new test weight uses the currently loaded tags.

## Gravity columns

A powered amethyst platform also halves ordinary gravity in the clear eight-block column directly above it. Stand over its centre and jump, or drop an item into the column and compare its fall with an item outside it. The field applies to players, living mobs that use regular gravity, and dropped items. It ends at the first obstruction, when the emitter is removed, or when an iron block is placed directly beneath the amethyst.

The server applies the player and mob gravity changes through Minecraft's gravity attribute. Flying, gliding, riding and swimming take priority over the field. Item motion uses the column at its current position. A Plumb Gauge test weight takes a snapshot at release.

## Time fields

Place a furnace, blast furnace, smoker or brewing stand directly above a waxed cut copper block. Put a redstone block against one of the copper block's four horizontal faces to run the machine twice as fast. Use a lapis block in the same position to run it at half speed. Matching emitters do not stack. When both kinds are present, the machine runs at its usual rate.

For a comparison, load matching recipes and fuel into an ordinary furnace and a furnace above each type of field. Watch the progress arrows, then swap or remove an emitter during cooking. The rate changes while the recipe and fuel keep their current progress.

A redstone field gives its machine two updates per server tick, and a lapis field gives it one update every other tick. The field affects only the supported machine directly above the plate. The world clock and server tick rate stay the same.

Data packs can customise the materials through the block tags `afterlaw:time_plates`, `afterlaw:time_accelerators` and `afterlaw:time_retarders`.

## Thermodynamics

- For a heater, place a lit campfire on a magma block. It thaws a connected powder snow cauldron into water.
- For a cooler, place an extinguished, dry campfire on packed ice. It turns a connected water cauldron into powder snow. Use a shovel to put out a campfire without waterlogging it.

Either a regular or a soul campfire works. Put the cauldron directly beside the campfire at the same height, or connect them with up to four solid copper or cut copper blocks in a straight horizontal line. Both waxed and oxidised variants work. Gaps, bends and other materials interrupt transfer.

The cauldron keeps its fill level when its contents change. A heater and a cooler feeding the same cauldron cancel out. Each active campfire checks its surroundings once every 20 game ticks and uses already loaded chunks.

Data packs can customise the materials through `afterlaw:thermal_heater_bases`, `afterlaw:thermal_cooler_bases` and `afterlaw:thermal_conductors`.

## Matter press

Place a dropper facing straight down on top of a smithing table. Put the ingredients in the dropper and send it a redstone pulse with a button, lever or circuit. Open the dropper to collect the result from its inventory.

| Inputs | Result |
| --- | --- |
| 1 sand and 4 clay balls | 1 terracotta |
| 9 cobblestone | 1 compressed cobblestone |
| 1 stone bricks block and 1 iron ingot | 1 reinforced stone bricks block |

Each pulse runs one recipe. Ingredients can span slots, and the press chooses the first complete recipe in table order. A press with no matching recipe or no room for the result keeps its inventory and gives the dropper's usual failed click. The recipes use ordinary ingredient stacks and leave renamed or otherwise modified stacks alone.

Unpack compressed cobblestone in any crafting grid to get nine cobblestone. Both added blocks drop themselves when mined with a pickaxe. Reinforced stone bricks have 3.5 hardness and 24 blast resistance, compared with 1.5 hardness and 6 blast resistance for ordinary stone bricks. Data packs can customise the press bed through `afterlaw:matter_press_beds`.

## Local energy

Craft an Energy Cell with four copper ingots in the corners, four redstone dust along the edges, and one amethyst shard in the centre. Collecting amethyst unlocks the recipe. The gold face points in the direction you face when placing the cell.

**Generate charge.** Sneak and put a normal daylight detector directly on top of a cell under open sky. The cell gains one charge for each point of the detector's signal strength every 20 game ticks. Removing the detector or covering the sky above it stops generation.

**Store charge.** Each cell holds 256 charge in the world save. Right-click any side to see the current charge in the action bar. A comparator reads the cell at strength 0 when empty, 15 when full and 1–14 in between. A pickaxe drops an empty cell.

**Transmit charge.** Point the output toward another cell facing the same direction. Connect them on the same level directly or with up to four waxed copper blocks or waxed cut copper blocks. The sender moves up to eight charge per pulse, limited by the space in the receiver. Cells can relay fresh charge on the following pulse. Unloaded chunks and breaks in the copper line interrupt transfer.

For example, place both cells facing east with one copper block between them. A daylight detector on the western cell supplies charge to the eastern cell. Data packs can customise the connection materials through `afterlaw:energy_conductors`.

## Life fields

Put a beehive or bee nest directly on a moss block and let bees bring in honey. Each hive checks for a target once every 40 game ticks. It spends one honey level for one successful effect, in this order.

1. **Thaw.** Remove up to 40 ticks of freezing from a chilled animal within three blocks of the hive's centre.
2. **Heal.** Restore half a heart to an injured animal within the same range.
3. **Grow.** Advance wheat, carrots, potatoes or beetroot by one stage. Use one of the four tiles beside the hive at its height, with moist farmland and light level 9 or higher.

The hive keeps its honey until a target needs help. Livestock include cows, sheep, pigs, chickens, rabbits, goats, horses, donkeys, mules and llamas. Data packs can customise the setup using `afterlaw:life_beds`, `afterlaw:life_crops` and `afterlaw:life_animals`.

## Space links

1. Put two lodestones on crying obsidian within 32 blocks of each other in the same dimension. Leave two air blocks above the destination.
2. Right-click the destination lodestone with a compass to bind it.
3. Return to the other lodestone. Hold the bound compass in your main hand and an ender pearl in your off hand. Sneak and right-click the departure lodestone.

A successful link places you on top of the destination and spends one pearl in survival. Ender pearls recover for 40 game ticks after a trip. The bound compass stays available for the same route. Bind a second compass to the other lodestone for the return trip.

Travel on foot and keep the landing clear of other living entities, solid blocks and fluids. Both anchors must be loaded and the landing must be inside the world border. A failed link keeps the pearl and shows the reason in the action bar. Data packs can change the support blocks through `afterlaw:space_bases`.

## Gravel assay

Place a dropper facing down on a calcite block. Load ordinary gravel and redstone dust, and send a redstone pulse. Each successful pulse spends one gravel and one redstone dust, then places one flint or sand in the dropper's inventory.

| Calcite setup | Flint | Sand |
| --- | --- | --- |
| Calcite alone | 25% | 75% |
| Amethyst against a horizontal side of the calcite | 50% | 50% |

Additional amethyst blocks give the same 50% chance. The press checks that either possible result fits once the inputs are removed. An incomplete or blocked operation keeps the inventory and gives the usual failed dropper click. Valid pulses use the world save's random sequence.

Data packs can change the beds and amplifiers through `afterlaw:probability_beds` and `afterlaw:probability_amplifiers`. If a block is in both press bed tags, it acts as a Matter press bed.

## Resonance links

1. Put a note block directly on an amethyst block. Keep the top clear for ordinary instruments.
2. Put a calibrated sculk sensor directly on a quartz block within 16 blocks of the note block. Take redstone output from one of the sensor's output faces.
3. Play the note with a rising redstone pulse or by punching the note block. Right-clicking tunes the pitch and plays the new note.

Pitch counts from zero on a newly placed note block. Pitches 0 through 14 send channels 1 through 15. Pitches 15 through 24 repeat channels 1 through 10. Power the sensor's marked input face with a matching signal strength to choose a channel. An unpowered input accepts all 15 channels.

The link travels at the normal vibration speed, and wool can block the path. The sensor uses its usual pulse, cooldown and distance-based signal strength. A comparator can read the received channel while the sensor is active. A quartz-supported receiver ignores surrounding activity and ordinary note blocks. Other sculk sensors still detect the note block play at the usual frequency.

Data packs can change the supports with `afterlaw:resonance_transmitter_bases` and `afterlaw:resonance_receiver_bases`.

## Photometer

Combine a daylight detector, tinted glass and a copper ingot in a crafting grid. The Photometer measures the block light directly above its top face once per second and sends a redstone signal between 0 and 15. It works beneath a roof and in dimensions without skylight.

| Mode | Top face | Redstone output |
| --- | --- | --- |
| Light | Sun | Measured block light |
| Darkness | Crescent | 15 minus the measured block light |

Right-click the Photometer with an empty hand to change modes. It remembers its mode when the world is saved. The detector responds when a nearby lamp switches on or off, and a tinted-glass partition can block its light path. Keep a light-blocking partition between a lamp and the sensor it is wired to if you want the sensor to respond only to other light sources. Mine the block with a pickaxe to recover it.

## Copper treatment station

Place a dropper facing horizontally on polished deepslate. Put a copper block directly in front of its opening. Load one kind of ordinary reagent into any dropper slot and send a rising redstone pulse.

| Reagent | Effect |
| --- | --- |
| Rotten flesh | Advance oxidation by one stage |
| Amethyst shard | Reverse oxidation by one stage |
| Honeycomb | Wax the current stage to preserve it |

A successful pulse spends one reagent and treats one copper block in place. Stairs keep their shape and waterlogging, doors update both halves, and a lit copper bulb stays lit. The station keeps its inventory when the target is waxed or unsuitable, when the treatment is already at its limit, or when different reagents are loaded together. You can scrape off wax with an axe before running another treatment.

Data packs can change the supporting blocks with `afterlaw:entropy_beds`. Sideways droppers on other blocks and vertical droppers keep their usual behavior.

## Causality links

1. Set up two Matter presses, gravel assays or copper treatment stations at the same height with a one-block gap between their droppers. You can mix station types.
2. Put a waxed copper grate in the gap and a copper bulb directly below the grate. A lit bulb enables the link in both directions. Use redstone to switch the bulb on or off.
3. Load each station with its own ingredients. Send one redstone pulse to a station to start the chain.

A station passes the trigger onward only after it completes its own recipe. An empty, blocked or ordinary dropper ends that branch. Other branches can continue. The chain checks at most eight droppers including the starter, and checks each dropper once even if the links form a loop or join again. Switching on a bulb prepares the link for the next pulse.

The link carries the trigger. Use ordinary item transport when you want to move ingredients or results. Each check uses loaded chunks and finishes in the starting pulse's game tick. Data packs can set which blocks serve as connectors using `afterlaw:causality_connectors`. All four waxed copper grates work by default.

## Foundation Atlas

Run `/afterlaw atlas` to open your research journal. Pick **Gravity** or **Time**. The discovery list shows what is complete, available or locked. Select an entry to see its prerequisites and equipment. The Gravity table keeps the baseline and field times in separate columns, and hovering over a drop band shows its distance range.

| Discovery | Required measurements |
| --- | --- |
| Field Notes | One baseline drop of at least four blocks |
| The Observer | Both baseline drop bands |
| Field Calibration | Both baseline bands and either field band |
| The Researcher | Both baseline bands and both field bands |

Compare drops from the same ledges with and without the active amethyst field. The short band runs from four blocks to under eight blocks. The long band starts at eight blocks and ends at the world's survey range. Search filters the discovery list, and Refresh reads the latest records from the server.

The journal belongs to your player in that world. Death and dimension changes preserve it. Opening the Atlas or checking a survey can award The Researcher from measurements recorded in an older build. The advancement appears in the AFTERLAW tab and uses a toast.

### Time chapter

Choose **Time** in `/afterlaw atlas`. Each trial measures one iron smelt in a regular furnace and records the elapsed game ticks in your journal.

1. Put one raw iron in a cold furnace. Leave its fuel and output slots empty.
2. Look at the furnace from within five blocks and run `/afterlaw time`. Add coal after the action bar confirms the trial.
3. Stay within eight blocks until the ingot finishes. Keep the input and Time field steady during the trial. You have one minute to complete it.
4. Repeat at normal speed, with a redstone block beside a waxed cut copper plate for acceleration, and with lapis beside the plate for slowdown.

The field discoveries require a baseline. You can record the two field trials in either order. The journal keeps the first valid reading for each rate and awards **Timekeeper** when all three are present. It measures from the first cooking update through completion, so the standard recipe takes 200, 100 and 399 game ticks at normal, accelerated and slowed rates. An interrupted trial keeps your saved readings.

## Developer API

The API provides registries for disciplines and declarative probe rules. The built-in discipline identifiers include `AfterlawApi.GRAVITY`, `AfterlawApi.TIME`, `AfterlawApi.THERMODYNAMICS`, `AfterlawApi.MATTER`, `AfterlawApi.ENERGY`, `AfterlawApi.LIFE`, `AfterlawApi.SPACE`, `AfterlawApi.PROBABILITY`, `AfterlawApi.RESONANCE`, `AfterlawApi.LIGHT`, `AfterlawApi.ENTROPY` and `AfterlawApi.CAUSALITY`. Compile against `io.github.gwsheridan.afterlaw:afterlaw-api:0.13.0`, built locally with `./gradlew :api:publishToMavenLocal`. Let AFTERLAW supply the API classes at runtime.

Register from your mod's common initialization on both physical sides before opening a world. Use your own namespace. Identifiers must be unique and registrations are closed when the server starts.

```java
import io.github.gwsheridan.afterlaw.api.AfterlawApi;
import io.github.gwsheridan.afterlaw.api.Discipline;
import io.github.gwsheridan.afterlaw.api.Identifier;
import io.github.gwsheridan.afterlaw.api.ProbeCondition;
import io.github.gwsheridan.afterlaw.api.ProbeLaw;

import java.util.Set;

// From your mod's common initialization:
var discipline = Identifier.parse("example:tides");
AfterlawApi.registerDiscipline(new Discipline(
    discipline, "discipline.example.tides", 0x247AB0));
AfterlawApi.registerProbeLaw(new ProbeLaw(
    Identifier.parse("example:tide_weight"), discipline,
    Set.of(ProbeCondition.COUPLED, ProbeCondition.POWERED),
    Set.of(ProbeCondition.GROUNDED), 5));
```

Add your translation key to your mod's language file. The engine accepts up to 32 probe rules, including the built-in amethyst rule. Each rule requires a coupled platform and may require or exclude additional conditions. A rule shifts test-weight gravity by 1 to 40 thousandths of a block per tick squared in either direction. Matching shifts are added together and applied to the base of 40. The final result is capped within 20 to 80. The built-in amethyst rule controls the gravity column.
