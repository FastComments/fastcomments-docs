Stilizovanje i opcije vidžeta su opisane u [dokumentaciji za prilagođavanje](/guide-customizations-and-configuration.html).

Opcije koje se postavljaju u kodu idu u objekat unutar `window.fcConfigs` u Smart Snippet-u, pored `tenantId`. Opcije koje ne zahtevaju kod mogu se postaviti u [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget), bez izmene snippet-a.

## Tamne pozadine

Vidžet detektuje tamnu pozadinu stranice i prelazi na svetli tekst. Ako detekcija ne odgovara dizajnu bloga, postavite `hasDarkBackground` u kodu. Pogledajte [Podrška za tamne pozadine](/guide-customizations-and-configuration.html#has-dark-background).

## Prilagođeni CSS

Vidžet se renderuje unutar iframe-a, tako da podešavanja dizajna bloga u DropInBlog-u i CSS vašeg sajta ne važe za njega. Dodajte stilove za vidžet pod `Custom CSS` u Widget Customization UI, ili ih prosledite putem opcije `customCSS`. Pogledajte [Prilagođeno stilizovanje](/guide-customizations-and-configuration.html#custom-css).