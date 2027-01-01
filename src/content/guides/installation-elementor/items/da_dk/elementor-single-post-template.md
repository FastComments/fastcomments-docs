En Single Post-skabelon oprettet i Elementors Theme Builder erstatter temaets skabelon for de indlæg, den gælder for. Temaets kommentarfelt er ikke en del af en Elementor-skabelon, så skabelonen skal bruge Elementors Post Comments-widget. Theme Builder og Post Comments-widgetten kræver Elementor Pro.

#### Tilføj Post Comments-widgetten

1. I WordPress-administrationen skal du gå til `Elementor > Theme Builder`.
2. Vælg Single Post-skabelonen, og klik på `Edit`. For at oprette en skabelon skal du klikke på plustegnet ved siden af `Single Post`.
3. Træk `Post Comments`-widgetten fra widgetpanelet til den position, hvor kommentarerne skal vises, f.eks. under `Post Content`-widgetten.
4. Under fanen `Content` i widgetten skal du lade `Skin` stå på `Theme Comments` og `Source` på `Current Post`.
5. Klik på `Publish`. For en ny skabelon skal du tilføje en visningsbetingelse, der vælger de indlæg, den gælder for, og klikke på `Save & Close`.

`Theme Comments` er den eneste skin, widgetten har. Den udsender WordPress' kommentarskabelon, som FastComments-pluginet erstatter med FastComments-widgetten. Med `Source` sat til `Current Post` viser hvert indlæg sin egen kommentartråd. Med `Source` sat til `Custom` viser hvert indlæg, der bruger skabelonen, kommentartråden fra det ene indlæg, du vælger.

Åbn et offentliggjort indlæg for at kontrollere resultatet. Tilføj kun én Post Comments-widget til en skabelon, fordi pluginet viser én kommentarwidget pr. side.

#### Hvis skabelonen ikke anvendes

En Single Post-skabelon gælder kun for indlæg, der bruger `Default Template` i deres sideindstillinger. Indlæg sat til Canvas, Full Width eller en anden skabelon bruger den ikke, selvom de opfylder visningsbetingelserne ([Opret en Single Post-skabelon](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).