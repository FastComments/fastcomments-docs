Dette afsnit gælder for opslag, der ikke er tildelt en Elementor Single Post-skabelon. Indholdet af opslaget kan skrives i WordPress-editoren eller bygges med Elementor.

Temaskabelonen udsender opslagets indhold efterfulgt af kommentarsektionen, og FastComments-pluginet erstatter kommentarsektionen. Der kræves ingen ændringer i Elementor. Elementors Hello Elementor-tema udsender kommentarskabelonen under indholdet af opslag og sider.

#### Sidelayout

Indstillingen `Page Layout` afgør, om temaskabelonen bruges. For at kontrollere det skal du åbne opslaget i Elementor-editoren og klikke på sideindstillings-ikonet i den øverste bjælke.

- `Theme` bruger det layout, der er defineret af temaet, hvilket inkluderer kommentarsektionen, hvis temaet har en.
- `Default` bruger det layout, der er valgt i Elementors webstedsindstillinger.
- `Elementor Canvas` og `Elementor Full Width` udsender kun det indhold, der er bygget i Elementor, med eller uden webstedets header og footer. De udsender ikke kommentarsektionen.

Hvis kommentarer mangler på et opslag eller en side, der bruger `Elementor Canvas` eller `Elementor Full Width`, skal du vælge `Theme` eller tilføje kommentarer med [HTML-widget'en](#elementor-html-widget).