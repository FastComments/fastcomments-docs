Stiliziranje i opcije widgeta opisane su u [dokumentaciji za prilagodbu](/guide-customizations-and-configuration.html).

Opcije postavljene u kodu idu u objekt koji se prosljeđuje `window.FastCommentsUI`. Opcije koje ne zahtijevaju kod mogu se postaviti u [sučelju za prilagodbu widgeta](https://fastcomments.com/auth/my-account/customize-widget).

## Tamna pozadina

Widget prepoznaje tamnu pozadinu stranice i prebacuje na svijetli tekst. Ako prepoznavanje ne odgovara dizajnu stranice, postavite `hasDarkBackground` u kodu. Pogledajte [Podrška za tamne pozadine](/guide-customizations-and-configuration.html#has-dark-background).

## Prilagođeni CSS

Widget se prikazuje unutar iframe-a, pa se CSS datoteke Neocities stranice ne primjenjuju na njega. Dodajte stilove za widget pod `Custom CSS` u sučelju za prilagodbu widgeta ili ih proslijedite opcijom `customCSS`. Pogledajte [Prilagođeno stiliziranje](/guide-customizations-and-configuration.html#custom-css).

Za uklanjanje zadanih stilova widgeta i stiliziranje od prazne osnove pogledajte [Onemogućavanje svih zadanih stilova](/guide-customizations-and-configuration.html#no-styles).