V skrbniškem vmesniku WordPress pojdite na `Plugins > Add Plugin`, poiščite `FastComments`, kliknite `Install Now` in nato `Activate`. Vtičnik lahko prenesete tudi s [wordpress.org](https://wordpress.org/plugins/fastcomments/) in naložite prek `Plugins > Add Plugin > Upload Plugin`.

Po aktivaciji kliknite `FastComments` v skrbniškem meniju. Nastavitev vpraša, ali je vaš račun v EU, poveže spletno mesto z računom FastComments in lahko naloži obstoječe komentarje WordPress s spletnega mesta. Stran za nastavitev pustite odprto, dokler nalaganje ni končano. Vsak korak nastavitve ter moderiranje, obvestila in SSO so opisani v [vodniku za WordPress](/guide-installation-wordpress.html).

#### Pravilnik vtičnikov Pagely

FastComments ni na Pagelyjevem [seznamu prepovedanih vtičnikov](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed).

Pagely [samodejno posodablja vtičnike WordPress](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), zato se nove različice vtičnika FastComments namestijo brez ročnih posodobitev.

#### Zahteve glede omrežja

Vsa komunikacija med vtičnikom in FastComments poteka kot odhodni HTTPS s strežnika WordPress na `fastcomments.com`, oz. `eu.fastcomments.com` za račune v EU. Komentarji se sinhronizirajo nazaj v WordPress s tem, da strežnik WordPress polla FastComments, zato FastComments ne odpira dohodnih povezav do spletnega mesta. Pagely zahteva podporno vstopnico in vnos IP na seznam dovoljenih v svojem WAF le za [dohodne povezave iz zunanjih sistemov](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), zato za FastComments ni treba poslati zahteve podpori Pagely.