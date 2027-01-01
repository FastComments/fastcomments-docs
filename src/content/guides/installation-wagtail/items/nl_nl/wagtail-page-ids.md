De commentaardraad wordt geïdentificeerd aan de hand van de Wagtail page ID, dus de draad volgt de paginarecord.

- Het verplaatsen van een pagina, of het wijzigen van de slug, behoudt de ID. De pagina behoudt zijn reacties.
- Het kopiëren van een pagina maakt een nieuwe pagina aan met een nieuwe ID. De kopie begint met een lege draad, en de originele pagina behoudt zijn reacties.
- Een alias van een pagina is een aparte pagina met zijn eigen ID. Deze heeft zijn eigen draad.

#### Vertaalde pagina's

In Wagtail is elke vertaling van een pagina een aparte pagina met zijn eigen ID. Standaard heeft elke vertaling daarom zijn eigen commentaardraad.

Vertalingen van dezelfde pagina delen dezelfde `translation_key` waarde, een UUID. Wagtail's `simple_translation` module behoudt deze waarde wanneer het een pagina naar een andere taal kopieert. Om één commentaardraad te tonen op alle vertalingen van een pagina, gebruik de translation key als `urlId` in `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Eén Draad voor Alle Vertalingen'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail geeft een pagina een nieuwe `translation_key` wanneer de pagina wordt gekopieerd in de page explorer, dus een kopie heeft nog steeds zijn eigen draad.

Kies de waarde voordat de site reacties heeft. Het wijzigen van `urlId` op een live site zorgt ervoor dat elke pagina een andere draad laadt, en reacties in de bestaande draden worden niet langer getoond.