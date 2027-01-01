Predložak koristi slug članka kao [urlId](/guide-customizations-and-configuration.html#url-id) svoje nit komentara. Nit ostaje vezana uz članak kada se promijeni njegov datum ili kategorija, ili kada promijenite postavku `ARTICLE_URL`.

#### Promjena sluga

Prema zadanim postavkama, Pelican generira slug iz naslova kada ga članak ne postavlja. Promjena naslova tada mijenja slug, a članak učitava novu, praznu nit. Postavite polje `Slug` u metapodacima članka kako bi slug ostao fiksiran:

[inline-code-attrs-start title = 'Članak s fiksnim slugom'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Komentari objavljeni pod prethodnim slugom zadržavaju se pod tim slugom.

#### Prevedeni članci

Pelican tretira članke s istim slugom i različitim vrijednostima `lang` kao prijevode jednih drugih. Budući da prijevodi dijele slug, sve jezične verzije članka prikazuju istu nit komentara.

Da biste svakom jeziku dali vlastitu nit, zamijenite redak `urlId` u `theme_overrides/article.html` sljedećim:

[inline-code-attrs-start title = 'Jedna nit po jeziku'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Donosite ovu odluku prije nego što stranica primi komentare. Kasnija promjena formata `urlId` odvaja članke od njihovih postojećih niti.

Ako postavite `ARTICLE_TRANSLATION_ID` na polje različito od `slug`, prijevodi mogu imati različite slugove, a svaki slug ima svoju nit.