# Apothic Spawners
This modification allows you to change the behavior of spawners.

## Breaking a spawner
If your own pickaxe is enchanted with "Silk Touch", you can break and take spawners with you. These can then be freely placed anywhere in the world. They will retain all their existing properties.

## New enchantment: "Capturing"
With this modification, a new enchantment is introduced to the game. This sword-only enchantment is called "Capturing" and gives mobs a chance to drop their spawn egg when they are killed. The enchantment has a maximum level of 3. Each level adds 0.5% to the drop chance, so a sword enchanted to level 3 has a 1.5% drop chance for spawn eggs.

## Modifying spawners
### Changing the type
Apothic Spawners gives the player the ability to change the type of mob spawners. To do this, you must hold the spawn egg in your main hand and right-click on the spawner block. The egg will be consumed, and the spawner will start spawning the corresponding mobs from that point on.

### Changing attributes
In addition to the spawner's type, other attributes can also be adjusted. This requires various items, which are also applied via right-click. The following table shows which modifiers to use for each attribute.

| Modifier item | Attribute | Explanation | Hint |
|-|-|-|-|
| Turtle Egg | Youthful | If possible, a baby mob is always spawning | |
| Piston | Spawn Range | Increases the radius mobs can spawn by 2 blocks | Default: 4<br />Maximum: 32 |
| Fermented Spider Eye | Spawn Count | Increases the number of spawned mobs by 2 | Default: 4<br />Maximum: 16 |
| Wool (any color) | Silent | Spawned mobs makes no sound |  |
| Redstone Comparator | Redstone Control | Makes a spawner requiring a redstone signal to be active |  |
| Prismarine Crystal | Activation Range | Increases the range a player must be within to the spawner to be active by 4 blocks | Default: 16<br />Maximum: 48 |
| Chorus Fruit | No AI | Entities have no AI (movement, fighting, ...) |  |
| Sugar | Min Spawn Delay | Reduces the number of ticks before the spawner will spawn new entities by 10 | Default: 200<br />Minimum: 20 |
| Ghast Tear | Max Entities | Increases the total number of entities allowed close to the spawner to spawn new mobs | Default: 6<br />Maximum: 32 |
| Clock | Max Spawn Delay | Reduces the maximum spawn delay between spawns by 20 ticks | Default: 800<br />Minimum: 20 |
| Pointed Dripstone | Initial Health | The initial health of spawned mobs is decreased by 5% | Default: 100%<br />Minimum: 20% |
| Nether Star | Ignore Players | The spawner does not need a player nearby to be active |  |
| Soul Lantern | Ignores Light | The spawner is also active if it is exposed to light |  |
| Conduit | Ignores Conditions | Ignores all spawn conditions |  |
| Echo Shard | Echoing | Spawned mobs will drop more loot when killed, increasing by level | Maximum of 3 levels |
| Campfire | Burning | Mobs will spawn burning |  |

> [!TIP]
> The effect of the modifier can be reversed by holding a Nether Quartz in your off-hand while using it. The quartz will **not** be consumed.
