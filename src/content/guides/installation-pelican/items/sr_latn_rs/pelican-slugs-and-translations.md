Šablon koristi slug članka kao [urlId](/guide-customizations-and-configuration.html#url-id) njegove niti komentara. Nit ostaje vezana za članak kada se promeni njegov datum ili kategorija, ili kada promenite podešavanje `ARTICLE_URL`.

#### Promena sluga

Podrazumevano, Pelican generiše slug iz naslova kada članak ne postavi svoj. Promena naslova tada menja slug, i članak učitava novu, praznu nit. Postavite polje `Slug` u metapodacima članka da slug ostane fiksiran:

[inline-code-attrs-start title = 'Članak sa fiksnim slugom'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Komentari objavljeni pod prethodnim slugom čuvaju se pod tim slugom.

#### Prevedeni članci

Pelican tretira članke sa istim slugom i različitim vrednostima `lang` kao prevode jednih drugih. Pošto prevodi dele slug, sve jezičke verzije članka prikazuju istu nit komentara.

Da biste svakom jeziku dali sopstvenu nit, zamenite liniju `urlId` u `theme_overrides/article.html` sledećim:

[inline-code-attrs-start title = 'Jedna nit po jeziku'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Donosite ovu odluku pre nego što sajt primi komentare. Kasnija promena formata `urlId` prekida vezu članaka sa njihovim postojećim nitima.

Ako postavite `ARTICLE_TRANSLATION_ID` na polje različito od `slug`, prevodi mogu imati različite slugove, i svaki slug ima svoju nit.