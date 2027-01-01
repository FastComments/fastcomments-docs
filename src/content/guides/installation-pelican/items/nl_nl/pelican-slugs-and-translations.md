Het sjabloon gebruikt de slug van het artikel als de [urlId](/guide-customizations-and-configuration.html#url-id) van zijn commentaardraad. De draad blijft aan het artikel gekoppeld wanneer de datum of categorie verandert, of wanneer je de instelling `ARTICLE_URL` wijzigt.

#### Een slug wijzigen

Standaard genereert Pelican de slug uit de titel wanneer een artikel er geen instelt. Het wijzigen van de titel wijzigt dan de slug, en het artikel laadt een nieuwe, lege draad. Stel het veld `Slug` in de metadata van het artikel in om de slug vast te houden:

[inline-code-attrs-start title = 'Artikel met een vaste slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Reacties die onder een eerdere slug zijn geplaatst, blijven onder die slug bewaard.

#### Vertaalde artikelen

Pelican behandelt artikelen met dezelfde slug en verschillende `lang`-waarden als vertalingen van elkaar. Omdat vertalingen een slug delen, tonen alle taalversies van een artikel dezelfde commentaardraad.

Om elke taal een eigen draad te geven, vervang je de regel `urlId` in `theme_overrides/article.html` door het volgende:

[inline-code-attrs-start title = 'Eén draad per taal'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Maak deze keuze voordat de site reacties ontvangt. Het later wijzigen van het `urlId`-formaat koppelt artikelen los van hun bestaande draden.

Als je `ARTICLE_TRANSLATION_ID` instelt op een ander veld dan `slug`, kunnen vertalingen verschillende slugs hebben, en heeft elke slug zijn eigen draad.