Stiliranje i opcije widgeta opisane su u [dokumentaciji za prilagodbu](/guide-customizations-and-configuration.html).

Opcije postavljene u kodu idu u objekt unutar `window.fcConfigs` u Smart Snippetu, uz `tenantId`. Opcije koje ne zahtijevaju kod mogu se postaviti u [sučelju za prilagodbu widgeta](https://fastcomments.com/auth/my-account/customize-widget), bez uređivanja isječka.

## Tamne pozadine

Widget otkriva tamnu pozadinu stranice i prebacuje se na svijetli tekst. Ako otkrivanje ne odgovara dizajnu bloga, postavite `hasDarkBackground` u kodu. Pogledajte [Podrška za tamne pozadine](/guide-customizations-and-configuration.html#has-dark-background).

## Prilagođeni CSS

Widget se prikazuje unutar iframea, pa postavke dizajna bloga u DropInBlog-u i CSS vaše web stranice ne primjenjuju se na njega. Dodajte stilove za widget pod `Custom CSS` u sučelju za prilagodbu widgeta ili ih proslijedite opcijom `customCSS`. Pogledajte [Prilagođeno stiliranje](/guide-customizations-and-configuration.html#custom-css).