Een Single Post-sjabloon die is gemaakt in de Theme Builder van Elementor vervangt de sjabloon van het thema voor de berichten waarop deze van toepassing is. Het commentaargedeelte van het thema maakt geen deel uit van een Elementor-sjabloon, dus de sjabloon heeft de Post Comments-widget van Elementor nodig. De Theme Builder en de Post Comments-widget vereisen Elementor Pro.

#### De Post Comments-widget toevoegen

1. Ga in de WordPress-admin naar `Elementor > Theme Builder`.
2. Selecteer de Single Post-sjabloon en klik op `Edit`. Om een sjabloon te maken, klik je op het plusteken naast `Single Post`.
3. Sleep de `Post Comments`-widget vanuit het widgetpaneel naar de positie waar de reacties moeten verschijnen, bijvoorbeeld onder de `Post Content`-widget.
4. Laat in het tabblad `Content` van de widget `Skin` ingesteld staan op `Theme Comments` en `Source` op `Current Post`.
5. Klik op `Publish`. Voeg bij een nieuwe sjabloon een weergavevoorwaarde toe die bepaalt op welke berichten de sjabloon van toepassing is, en klik op `Save & Close`.

`Theme Comments` is de enige skin die de widget heeft. Deze geeft het WordPress-commentaarsjabloon weer, dat door de FastComments-plugin wordt vervangen door de FastComments-widget. Met `Source` ingesteld op `Current Post` toont elk bericht zijn eigen commentaardraad. Met `Source` ingesteld op `Custom` toont elk bericht dat de sjabloon gebruikt de commentaardraad van het ene bericht dat je selecteert.

Open een gepubliceerd bericht om het resultaat te controleren. Voeg slechts één Post Comments-widget toe aan een sjabloon, omdat de plugin één commentaarwidget per pagina weergeeft.

#### Als de sjabloon niet wordt toegepast

Een Single Post-sjabloon is alleen van toepassing op berichten die `Default Template` gebruiken in hun pagina-instellingen. Berichten die zijn ingesteld op Canvas, Full Width of een andere sjabloon gebruiken deze niet, zelfs niet als ze voldoen aan de weergavevoorwaarden ([Create a Single Post template](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).