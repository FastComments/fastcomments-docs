Skabelonen bruger artiklens slug som [urlId](/guide-customizations-and-configuration.html#url-id) for dens kommentartråd. Tråden forbliver knyttet til artiklen, når dens dato eller kategori ændres, eller når du ændrer `ARTICLE_URL`-indstillingen.

#### Ændring af en slug

Som standard genererer Pelican sluggen ud fra titlen, når en artikel ikke selv angiver en. Ændres titlen, ændres sluggen også, og artiklen indlæser en ny, tom tråd. Sæt `Slug`-feltet i artikelens metadata for at holde sluggen fast:

[inline-code-attrs-start title = 'Artikel med fast slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Kommentarer, der er sendt under en tidligere slug, gemmes under den slug.

#### Oversatte artikler

Pelican behandler artikler med samme slug og forskellige `lang`-værdier som hinandens oversættelser. Da oversættelser deler slug, viser alle sprogversioner af en artikel den samme kommentartråd.

For at give hvert sprog sin egen tråd skal du erstatte `urlId`-linjen i `theme_overrides/article.html` med følgende:

[inline-code-attrs-start title = 'Én tråd pr. sprog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Træff dette valg, før sitet modtager kommentarer. Ændring af `urlId`-formatet senere frakobler artiklerne fra deres eksisterende tråde.

Hvis du sætter `ARTICLE_TRANSLATION_ID` til et andet felt end `slug`, kan oversættelser have forskellige slugs, og hver slug har sin egen tråd.