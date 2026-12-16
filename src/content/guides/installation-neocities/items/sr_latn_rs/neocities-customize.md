Stilizovanje i opcije vidžeta su opisane u [dokumentaciji za prilagođavanje](/guide-customizations-and-configuration.html).

Opcije koje se postavljaju u kodu idu u objekat koji se prosleđuje `window.FastCommentsUI`. Opcije koje ne zahtevaju kod mogu se postaviti u [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget).

## Tamne pozadine

Vidžet detektuje tamnu pozadinu stranice i prelazi na svetli tekst. Ako detekcija ne odgovara dizajnu sajta, postavite `hasDarkBackground` u kodu. Vidite [Podrška za tamne pozadine](/guide-customizations-and-configuration.html#has-dark-background).

## Prilagođeni CSS

Vidžet se renderuje unutar iframe-a, pa se CSS fajlovi Neocities sajta ne primenjuju na njega. Dodajte stilove za vidžet pod `Custom CSS` u Widget Customization UI, ili ih prosledite opcijom `customCSS`. Vidite [Prilagođeno stilizovanje](/guide-customizations-and-configuration.html#custom-css).

Da biste uklonili podrazumevane stilove vidžeta i stilizovali ga od prazne osnove, vidite [Onemogućavanje svih podrazumevanih stilova](/guide-customizations-and-configuration.html#no-styles).