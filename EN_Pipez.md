# Pipez
The "Pipez" modification adds a piping system to the game. This system allows for perfect automation of the [Storage Drawers](EN_StorageDrawers) storage system, which was a request from Tobinator.

To start, you'll need an "Item Pipe." This can be crafted from iron, dispensers, and redstone dust.

<div align="center">

 ![Crafting recipe of the "Item Pipe"](img/Pipez_RecipePipe.png)

</div>

To configure the pipes, a "Pipe Wrench" item is also required. Its creation only needs two sticks and two flint.

<div align="center">

 ![Crafting recipe of the Pipe Wrench](img/Pipez_RecipeWrench.png)

</div>

These pipes can then connect chests, barrels, and other blocks that have their own inventory. The whole setup looks like the following screenshot.

<div align="center">

  ![Two chests, connected with four Item Pipes](img/Pipez_SetupChestWithFourPipes.png)

</div>

To now ensure that items are automatically transferred from the left chest to the right, you need to right-click on the connection point between the pipe and the chest while holding the wrench and sneaking. The connector will then change its shape, and a small plate will appear on the chest.

<div align="center">

  ![Item Pipe marked as output](img/Pipez_SetupChestWithOutputPipe.png)

</div>

The behavior of the pipes can be modified using the "Pipe Modification" item. For example, they can be deactivated with a redstone signal, or controlled by rules dictating how items are distributed to targets (closest target first, furthest target first, …).