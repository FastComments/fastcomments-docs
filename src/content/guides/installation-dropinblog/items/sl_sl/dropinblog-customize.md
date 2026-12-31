Možnosti za oblikovanje in pripomočke so opisane v [dokumentaciji za prilagoditve](/guide-customizations-and-configuration.html).

Možnosti, nastavljene v kodi, gredo v objekt znotraj `window.fcConfigs` v Smart Snippet, poleg `tenantId`. Možnosti, ki ne zahtevajo kode, je mogoče nastaviti v [uporabniškem vmesniku za prilagoditev pripomočka](https://fastcomments.com/auth/my-account/customize-widget), brez urejanja izrezka.

## Temna ozadja

Pripomoček zazna temno ozadje strani in preklopi na svetlo besedilo. Če zaznavanje ne ustreza oblikovanju bloga, nastavite `hasDarkBackground` v kodi. Glejte [Podpora temnim ozadjem](/guide-customizations-and-configuration.html#has-dark-background).

## CSS po meri

Pripomoček se izrisuje znotraj iframe, zato nastavitve oblikovanja bloga v DropInBlog in CSS vašega spletnega mesta nanj ne vplivajo. Dodajte sloge za pripomoček pod `Custom CSS` v uporabniškem vmesniku za prilagoditev pripomočka, ali pa jih podajte z možnostjo `customCSS`. Glejte [Oblikovanje po meri](/guide-customizations-and-configuration.html#custom-css).