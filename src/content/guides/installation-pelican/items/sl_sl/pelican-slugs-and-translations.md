Predloga uporablja slug članka kot [urlId](/guide-customizations-and-configuration.html#url-id) njegove niti komentarjev. Nit ostane pripeta članku, ko se spremeni njegov datum ali kategorija, ali ko spremenite nastavitev `ARTICLE_URL`.

#### Sprememba sluga

Privzeto Pelican ustvari slug iz naslova, če ga članek ne nastavi. Sprememba naslova torej spremeni slug, članek pa naloži novo, prazno nit. Da slug ostane nespremenjen, nastavite polje `Slug` v metapodatkih članka:

[inline-code-attrs-start title = 'Članek s fiksiranim slugom'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Komentarji, objavljeni pod prejšnjim slugom, ostanejo shranjeni pod tem slugom.

#### Prevedeni članki

Pelican članke z istim slugom in različnimi vrednostmi `lang` obravnava kot prevode drug drugega. Ker prevodi delijo slug, vse jezikovne različice članka prikazujejo isto nit komentarjev.

Da ima vsak jezik svojo nit, zamenjajte vrstico `urlId` v `theme_overrides/article.html` z naslednjim:

[inline-code-attrs-start title = 'Ena nit na jezik'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

To odločitev sprejmite, preden spletna stran prejme komentarje. Poznejša sprememba formata `urlId` članke odklopi od obstoječih niti.

Če nastavite `ARTICLE_TRANSLATION_ID` na polje, ki ni `slug`, imajo lahko prevodi različne sluge, vsaka sluga pa ima svojo nit.