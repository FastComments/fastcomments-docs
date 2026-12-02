Sektioner for kanal og struktur giver deres indlæg URL'er gennem indstillingen `Entry URI Format`. Når Craft matcher en forespørgsel til et indlæg, renderer den sektionens tildelte `Template` og giver skabelonen en `entry`-variabel.

1. I kontrolpanelet skal du gå til `Settings` → `Sections`.
2. Klik på den sektion, hvis indlæg skal have kommentarer, for eksempel en blogkanal.
3. Notér stien i sektionens `Template`-indstilling. Skabelonfilen ligger i projektets `templates/`-mappe.

Hvis du tilføjer widgetten til denne skabelon, begrænses kommentarerne til indlæg i den pågældende sektion. For at tilføje kommentarer til indlæg i flere sektioner skal du enten gentage næste trin i hver sektions skabelon eller tilføje widgetten til et delt layout som beskrevet i [Tilføjelse af widgetten til et delt layout](#craft-cms-shared-layout).