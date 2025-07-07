# Storage Drawers
Die „Storage Drawers“-Modifikation ist den alten „Life in the Woods“ (später „After Humans“)-Veteranen bestens bekannt. Es führt ein Lagersystem ein, dessen Blöcke als Schubladen konzipiert sind. Es lässt sich mithilfe der [Pipez](DE_Pipez)-Mod perfekt automatisieren. Die Schubladen gibt es in unterschiedlichen Ausführungen - einzelne Schubladen, 1x2-Schubladen, 2x2-Schubladen, … - jeweils als ganzer oder als halber Block. Die Schubladen existieren in jeder Holzsorte. Die Anzahl der möglichen Stacks in den Schubladen ist je nach Ausführung unterschiedlich, lässt sich aber auch über Lagererweiterungen vergrößern.

<div align="center">

  ![3x4 Blöcke großer Aufbau von 1x2-Eichenschubladen](/img/StorageDrawers_SetupRack.png "3x4 Blöcke großer Aufbau von 1x2-Eichenschubladen")

</div>

Die Spielenden können den in der Hand gehaltenen Stack mit einem einfachen Rechtsklick in die Schublade, auf die geschaut wird, hinein legen. Ein Doppelklick legt alle Stacks aus dem Spielerinventar ab, sofern die Schublade noch genügend Platz hat. Andernfalls wird sie bis zur maximalen Kapazität gefüllt.

Mit einem Linksklick wird ein einzelnes Item aus der fokussierten Schublade entnommen. Wenn während des Linksklicks die Schleichen-Taste gedrückt gehalten wird, wird ein vollständiger Stack entnommen (64 Holz, 16 Enderperlen, …).

Lagererweiterungen können angebracht werden, indem man einen einfachen Rechtsklick auf die Schublade durchführt, während man die anzubringende Erweiterung in der Hand hält. Alternativ kann mit **leerer** Hand ein Rechtsklick auf die Schublade ausgeführt werden, während man am Schleichen ist. Dann öffnet sich die Verwaltungsoberfläche für diese Schublade, in die die Erweiterungen eingelegt werden können. Dabei wird auch immer das Stack-Limit angezeigt.

<div align="center">

  ![Verwaltung eines Schubladen-Blocks mit aktiven Erweiterungen](/img/StorageDrawers_DrawerManagement_DE.png "Verwaltung eines Schubladen-Blocks mit aktiven Erweiterungen")

</div>

> [!NOTE]
> Für jede Erweiterung gilt das Basis-Stacklimit als Ausgang der Berechnung. Die Summe aller Multiplikatoren ergibt das neue Stacklimit.
>
> **Beispiel**<br />
> Basis-Stacklimit: 16 Stacks<br />
> Aktive Erweiterungen: 2x zweifaches Limit, 1x 32-faches Limit<br />
> Rechnung: (2 x 16) + (2 x 16) + (32 x 16)<br />
> Ergebnis: 576 Stacks

## Automatisierung
Wenn an ein Set von Schubladen-Blöcken ein „Schubladennetzwerkeingang“ angeschlossen ist, kann eine Kiste an diesen über Rohre oder Trichter angeschlossen werden. Dieser Netzwerkeingang verteilt die erhaltenen Items dann über eine Distanz von 50 Blöcken an die zur Verfügung stehenden Schubladen. Ist ein Item nicht verteilbar, weil beispielsweise keine Schublade mehr frei ist, dann bleibt dieses Element in dem ursprünglichen Inventar liegen.

<div align="center">

  ![Beispielhafter Aufbau einer automatischen Sortierung](/img/StorageDrawers_SetupAutomation.png "Beispielhafter Aufbau einer automatischen Sortierung")

</div>
