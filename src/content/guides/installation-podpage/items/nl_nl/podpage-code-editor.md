De visuele editor van Podpage kan handgeschreven HTML herschrijven wanneer een pagina wordt opgeslagen. Podpage beschrijft de `<>` bronweergave als geschikt voor embeds en kleine snippets, en biedt een code-editor voor pagina's waar de HTML exact zoals geschreven moet blijven.

Als de widget niet meer verschijnt nadat de pagina is bewerkt, kan het zijn dat de visuele editor de FastComments-code heeft gewijzigd. Om dit te voorkomen, zet de pagina over naar de code-editor:

1. Ga in het Podpage-dashboard naar `Pages`, open de aangepaste pagina en klik op `Edit Page`.
2. Klik bovenaan de editor op `Switch to the code editor`. Podpage slaat de pagina op en heropent deze in de code-editor.
3. Controleer of de FastComments-code volledig is, en plak deze opnieuw als dat niet zo is.
4. Klik op `Save`.

Terugschakelen naar de visuele editor kan ertoe leiden dat deze bij de eerste keer opslaan van de pagina delen van de HTML herschrijft of verwijdert.

#### Canvas Pages

Een aangepaste pagina waarvan de `Page Style` is ingesteld op `Canvas` heeft geen inhoudskolom, waardoor de widget de volledige breedte van de pagina vult. Podpage-pagina's laden Bootstrap 4, dus de widget kan de standaard inhoudsbreedte krijgen door de FastComments-code in een element met de `container`-klasse te plaatsen:

[inline-code-attrs-start title = 'Container voor een Canvas-pagina'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Plak hier de FastComments-code -->
</div>
[inline-code-end]