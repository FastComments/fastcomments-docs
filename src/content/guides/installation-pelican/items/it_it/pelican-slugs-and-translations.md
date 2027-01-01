Il template usa lo slug dell'articolo come [urlId](/guide-customizations-and-configuration.html#url-id) del suo thread di commenti. Il thread resta collegato all'articolo quando cambiano la sua data o categoria, o quando modifichi l'impostazione `ARTICLE_URL`.

#### Modificare uno Slug

Per impostazione predefinita, Pelican genera lo slug dal titolo quando un articolo non ne imposta uno. Modificare il titolo cambia quindi lo slug, e l'articolo carica un nuovo thread vuoto. Imposta il campo `Slug` nei metadati dell'articolo per mantenere lo slug fisso:

[inline-code-attrs-start title = 'Articolo con Slug Fisso'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

I commenti pubblicati con uno slug precedente restano associati a quello slug.

#### Articoli Tradotti

Pelican tratta gli articoli con lo stesso slug e valori `lang` diversi come traduzioni l'uno dell'altro. Poiché le traduzioni condividono lo slug, tutte le versioni linguistiche di un articolo mostrano lo stesso thread di commenti.

Per dare a ogni lingua il proprio thread, sostituisci la riga `urlId` in `theme_overrides/article.html` con la seguente:

[inline-code-attrs-start title = 'Un Thread per Lingua'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Prendi questa decisione prima che il sito riceva commenti. Modificare il formato di `urlId` in un secondo momento scollega gli articoli dai loro thread esistenti.

Se imposti `ARTICLE_TRANSLATION_ID` su un campo diverso da `slug`, le traduzioni possono avere slug diversi, e ogni slug ha il proprio thread.