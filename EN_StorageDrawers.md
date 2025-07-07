# Storage Drawers
The "Storage Drawers" modification is well-known to veterans of the old "Life in the Woods" (later "After Humans") modpacks. It introduces a storage system designed as drawers. It can be perfectly automated with the help of the [Pipez](EN_Pipez) mod. The drawers come in various designs—single drawers, 1x2 drawers, 2x2 drawers, and so on—each available as a full or half block. These drawers exist in every wood type. The number of possible stacks within the drawers varies by design but can also be increased via storage upgrades.

<div align="center">

  ![3x4 blocks big setup of 1x2 drawers](img/StorageDrawers_SetupRack.png)

</div>

Players can deposit the stack they're holding into the drawer they're looking at with a simple right-click. A double-click will deposit all stacks of that item from the player's inventory, provided the drawer has enough space. Otherwise, it will be filled to its maximum capacity.

A left-click will retrieve a single item from the focused drawer. If the sneak key is held down during a left-click, a full stack will be retrieved (e.g., 64 wood, 16 Ender Pearls).

Storage upgrades can be applied by right-clicking the drawer while holding the upgrade. Alternatively, you can right-click an drawer while sneaking with **empty** hand. This will open the management interface for that drawer, where upgrades can be inserted. The stack limit will also be displayed there.

<div align="center">

  ![Management of a drawer block with active upgrades](img/StorageDrawers_DrawerManagement_EN.png)

</div>

> [!NOTE]
> For each upgrade, the base stack limit is used as the starting point for calculation. The sum of all multipliers gives the new stack limit.
>
> **Beispiel**<br />
> Base stack limit: 16 stacks<br />
> Active upgrades: 2x two-time limit, 1x 32-time limit<br />
> Calculation: (2 x 16) + (2 x 16) + (32 x 16)<br />
> Result: 576 Stacks

## Automatisierung
If a "Drawer Controller" is connected to a set of drawer blocks, a chest can be connected to it via pipes or hoppers. This controller then distributes the received items to the available drawers within a 50-block range. If an item cannot be distributed, for instance, because no drawer is free, the item will remain in the original inventory.

<div align="center">

  ![Example setup for automated sorting](img/StorageDrawers_SetupAutomation.png)

</div>
