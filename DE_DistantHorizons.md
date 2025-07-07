# Distant Horizons
Bei „Distant Horizons“ handelt es sich um eine Modifikation, die ich erst kürzlich entdeckt habe. Sie sorgt dafür, dass man extrem weit schauen kann - in der Standardkonfiguration ganze 256 Chunks weit. Normalerweise lässt sich die maximale Sichtweite auf nur 32 Chunks einstellen, serverseitig ist es jedoch standardmäßig limitiert auf 10 Chunks. Doch auch die besten Rechner haben mit der maximalen Sichtweite zu kämpfen, da diese live gerendert werden.

Distant Horizons verwendet hier einen anderen Ansatz. Bereits gesehende Chunks werden dabei lokal auf der Festplatte abgespeichert. Er wird dabei mit dem clientseitig konfigurierten Detaillevel (kurz LOD → Level of Detail) abgelegt. Dargestellt wird es dann in vereinfachter Form, was für keine (oder im Extremfall nur sehr geringe) Performance-Einbußen sorgt.

Das Rendering der Blöcke kann in den Optionen ganz einfach deaktiviert werden, indem der dazugehörige Button verwendet wird und die Einstellung „Enable Rendering“ auf „False“ umgestellt wird.

<div align="center">

  ![Einstellungen der "Distant Horizons"-Mod erreicht man über diesen Button](/img/DistantHorizons_DE.png)

</div>
