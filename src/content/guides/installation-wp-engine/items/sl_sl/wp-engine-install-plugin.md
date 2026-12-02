V skrbniškem vmesniku WordPress pojdite na `Plugins > Add Plugin`, poiščite `FastComments`, kliknite `Install Now` in nato `Activate`. Vtičnik lahko prenesete tudi s [wordpress.org](https://wordpress.org/plugins/fastcomments/) in naložite prek `Plugins > Add Plugin > Upload Plugin`.

Po aktivaciji kliknite `FastComments` v skrbniškem meniju. Nastavitev vpraša, ali je vaš račun v EU, poveže spletno mesto z računom FastComments in lahko naloži obstoječe komentarje WordPress spletnega mesta. Stran za nastavitev pustite odprto, dokler nalaganje ne konča. Vsak korak nastavitve, pa tudi moderiranje, obvestila in SSO, so opisani v [vodniku za WordPress](/guide-installation-wordpress.html).

#### Pravilnik o vtičnikih WP Engine

FastComments ni na WP Enginejevem [seznamu prepovedanih vtičnikov](https://wpengine.com/support/disallowed-plugins/). WP Engine navaja, da je ta seznam edini vir resnice za prepovedane vtičnike.

#### Omrežne zahteve

Vsa komunikacija med vtičnikom in FastComments poteka kot odhodni HTTPS s strežnika WordPress na `fastcomments.com` oz. `eu.fastcomments.com` za račune v EU. Komentarji se sinhronizirajo nazaj v WordPress tako, da strežnik WordPress anketira FastComments, zato FastComments ne odpira dohodnih povezav do spletnega mesta.

Nastavitvena stran vtičnika kliče REST API poti, dostopne le skrbnikom, na spletnem mestu pod `/wp-json/fastcomments/v1/api/`, zahtevane kot `/index.php?rest_route=/fastcomments/v1/api/...`. Te poti sprejemajo samo zahteve prijavljenih skrbnikov.