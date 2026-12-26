Včasih mora FastComments poslati e-pošto vašim uporabnikom, še posebej, če ne uporabljate Secure SSO.

Primeri tega vključujejo potrditev njihovega računa ali aktivnosti pri prvem komentiranju. FastComments
jim bo prav tako pošiljal obvestila o odgovorih na njihove komentarje.

Ko FastComments pošilja e-pošto vašim uporabnikom, bomo uporabili privzeto ime pošiljatelja (From Name) in e-poštni naslov `FastComments Robot` ter `noreply@fastcomments.com`.

Uporabili bomo tudi svoj logotip v nogi teh e-poštnih sporočil.

Če imate FastComments Flex, Pro ali Unlimited, je vse to mogoče prilagoditi za vsako domeno posebej prek strani "My Domains":

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Obrazec nastavitev e-pošte za posamezno domeno s polji za ime pošiljatelja, e-poštni naslov pošiljatelja in nalaganje logotipa'; title='Prilagoditev imena pošiljatelja, e-pošte in logotipa' app-screenshot-end]

Pri prilagajanju logotipa, prikazanega v e-poštnih sporočilih, poskrbite, da je velikost, ki jo nalagate, enaka velikosti, ki jo želite prikazati v nogi e-poštnega sporočila.

### Pri prilagajanju `From Domain`

Če prilagodite `From Domain`, morajo ponudniki e-pošte in e-poštni odjemalci vedeti, da je FastComments pooblaščen za pošiljanje e-pošte v vašem imenu. V nasprotnem primeru
bo določitev `From Domain` brez upoštevanja spodnjih korakov verjetno povzročila, da bo e-pošta končala v neželeni pošti.

#### 1. Nastavitev SPF

Da FastCommentsu omogočite varno pošiljanje e-pošte v imenu vaše domene, poskrbite, da dodate SPF zapis, ki nam to dovoljuje.

Poskrbite, da obstajajo SPF zapisi, ki dovoljujejo `mail.fastcomments.com` in `sib.fastcomments.com` pošiljanje pošte v imenu vaše domene.

Več informacij o tem najdete tukaj: https://mailtrap.io/blog/multiple-spf-records/

#### 2. Nastavitev DKIM

Poleg SPF bi morali nastaviti tudi DKIM. Ko je vaša DNS konfiguracija pripravljena, lahko na strani za konfiguracijo domen kliknete "Show Advanced",
da prikažete DKIM nastavitve za posamezno domeno.

Za nastavitev DKIM konfiguracije lahko [pokličete tudi API](/guide-api.html#domain-config-structure).

### Povezave za odjavo

Pri uporabi SSO je mogoče funkcije za odjavo, uporabljene v e-pošti in obvestilih, prilagoditi [prek API-ja DomainConfigs](/guide-api.html#domain-config-structure).

### Zakrivanje povezav v e-pošti

Če ugled domene vašega spletnega mesta povzroča, da obvestila po e-pošti končajo v neželeni pošti, lahko gumbe "view comment" usmerite prek `fastcomments.com` namesto neposrednega povezovanja na vašo stran. Ponudniki poštnih predalov ocenjujejo vsako povezavo v telesu e-poštnega sporočila glede na ugled ciljne strani, zato ko je vaša domena označena, gole povezave prispevajo k oceni neželene pošte ne glede na to, kako čista je vaša nastavitev pošiljanja.

To omogočite pod "Show Advanced" na strani My Domains, v razdelku "Email Link Obfuscation". Nastavitev velja za posamezno domeno.

Ko je omogočeno, so povezave v e-poštnih sporočilih o omembah, odgovorih, novih komentarjih, naročenih straneh, komentarjih profila in povzetkih prepisane v kratke žetone, ki ob kliku preusmerijo na izvirno stran. Cilj je vezan na vašega najemnika: preusmeritev naprej usmerja samo na URL-je, katerih gostitelj se ujema z eno od vaših konfiguriranih domen, žetoni pa samodejno potečejo po 30 dneh.

Izkušnja po kliku se ne spremeni. Bralci še vedno pristanejo na vaši strani s komentarjem, pomaknjenim v vidno polje.