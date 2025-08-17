# Apothic Spawners
Diese Modifikation ermöglicht es, das Verhalten von Spawnern zu verändern.

## Spawner abbauen
Ist die eigene Spitzhacke mit „Behutsamkeit“ verzaubert, dann lassen sich Spawner abbauen und mitnehmen. Diese können dann nach Belieben frei in der Spielwelt platziert werden. Dabei behalten sie sämtliche vorhandenen Eigenschaften.

## Neue Verzauberung: „Capturing“
Mit der Modifikation hält eine neue Verzauberung Einzug in das Spiel. Dieser für Schwerter verfügbare Zauber heißt „Capturing“  und gibt Mobs die Chance, ihr Spawn-Ei fallen zu lassen, wenn diese getötet werden. Die Verzauberung hat ein maximales Level von 3. Jedes Level fügt der Drop-Chance 0,5% hinzu - Ein auf Stufe 3 verzaubertes Schwert hat 1,5% Drop-Chance für die Spawn-Eier.

## Spawner verändern
### Typ ändern
Apothic Spawners gibt dem Spieler die Möglichkeit, den Typ von Mob-Spawnern zu verändern. Hierfür muss man das Spawn-Ei in die Haupthand nehmen und mit Rechtsklick auf den Spawner-Block klicken. Das Ei wird verbraucht, und der Spawner lässt ab diesem Zeitpunkt die entsprechenden Mobs erscheinen.

### Attribute ändern
Neben dem Typ des Spawners lassen sich auch andere Attribute der Spawner anpassen. Hierfür sind verschiedene Items notwendig. Auch diese werden via Rechtsklick angewandt. Die folgende Tabelle zeigt, welche Modifier für welches Attribut zu verwenden sind.

| Modifikator | Attribut | Erklärung | Hinweis |
|-|-|-|-|
| Schildkrötenei | Jugendlich | Wenn möglich, spawnt immer ein Baby-Mob |  |
| Kolben | Spawn-Reichweite | Erhöht den Radius, in dem Mobs spawnen können, um 2 Blöcke | Standard: 4<br />Maximum: 32 |
| Fermentiertes Spinnenauge | Spawn-Anzahl | Erhöht die Anzahl der gespawnten Mobs um 2 | Standard: 4<br />Maximum: 16 |
| Wolle (beliebige Farbe) | Lautlos | Gespawnte Mobs machen keine Geräusche |  |
| Redstone-Komparator | Redstone-Steuerung | Ein Sapwner benötigt ein Redstone-Signal, um aktiv zu sein |  |
| Prismarinkristalle | Aktivierungs-Reichweite | Erhöht die Reichweite, in der sich ein Spieler zum Spawner befinden muss, um diesen zu aktivieren, um 4 Blöcke | Standard: 16<br />Maximum: 48 |
| Chorusfrucht | Keine KI | Entitäten haben keine KI (Bewegung, Kämpfen, ...) |  |
| Zucker | Minimale Spawn-Verzögerung | Verringert die Anzahl der Ticks, bevor der Spawner neue Entitäten spawnt, um 10 | Standard: 200<br />Minimum: 20 |
| Ghast-Träne | Maximale Entitäten | Erhöht die Gesamtzahl der Entitäten, die sich in der Nähe des Spawners befinden dürfen, damit neue Mobs spawnen | Standard: 6<br />Maximum: 32 |
| Uhr | Maximale Spawn-Verzögerung | Reduziert die maximale Spawn-Verzögerung zwischen Spawns um 20 Ticks | Standard: 800<br />Minimum: 20 |
| Spitzer Tropfstein | Initiale Gesundheit | Die anfängliche Gesundheit der gespawnten Mobs wird um 5% reduziert | Standard: 100%<br />Minimum: 20% |
| Netherstern | Ignoriere Spieler | Der Spawner benötigt keinen Spieler in der Nähe, um aktiv zu sein |  |
| Seelenlaterne | Ignoriert Licht | Der Spawner ist auch aktiv, wenn er Licht ausgesetzt ist |  |
| Aquisator | Ignoriert Bedingungen | Ignoriert alle Spawn-Bedingungen |  |
| Echoscherbe | Wiederhallend | Gespawnte Mobs lassen bei Tötung mehr Loot fallen, erhöht sich pro Level | Maximal 3 Level |
| Lagerfeuer | Brennend | Mobs spawnen brennend |  |

> [!TIP]
> Der Effekt des Modifikators kann umgedreht werden, wenn während der Nutzung ein Netherquarz in der zweiten Hand gehalten wird. Dieser wird **nicht** verbraucht.
