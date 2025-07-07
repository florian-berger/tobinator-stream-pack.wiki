# Distant Horizons
"Distant Horizons" is a modification I recently discovered. It allows you to see extremely far – a full 256 chunks in the standard configuration. Normally, the maximum render distance can only be set to 32 chunks, but on the server side, it is typically limited to 10 chunks by default. However, even the best computers struggle with the maximum render distance because it's rendered live.

Distant Horizons uses a different approach here. Already viewed chunks are stored locally on the hard drive. They are saved with the client-side configured level of detail (LOD). It is then displayed in a simplified form, which results in no (or, in extreme cases, very minimal) performance loss.

The rendering of blocks can be easily deactivated in the options by using the corresponding button and setting "Enable Rendering" to "False."

<div align="center">

  ![Settings of the "Distant Horizons" mod can be accessed using this button](img/DistantHorizons_EN.png)

</div>
