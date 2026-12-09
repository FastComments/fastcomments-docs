Widget FastComments se naloži samo na domenah, navedenih na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains) vašega računa. Dodajte vsako domeno, na kateri se spletno mesto odpre, vključno s produkcijskimi, staging in predoglednimi imeni gostiteljev.

#### Predogledni URL-ji

Aplikacija brez primarne domene se v predoglednem načinu streži na poddomeni `*.pressdns.com`, vse predpomnjenje pa je na predoglednih URL-jih onemogočeno ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Če želite preizkusiti FastComments na predoglednem URL-ju, dodajte to ime gostitelja na stran za konfiguracijo domen.

#### Staging spletna mesta

Pagely staging spletno mesto je ločena aplikacija z lastno primarno domeno, običajno poddomeno, kot je `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Dodajte staging domeno na stran za konfiguracijo domen.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopira tako datoteke kot zbirko podatkov, zato staging spletno mesto, klonirano iz produkcije, ohrani nastavitve vtičnika FastComments in žeton, ki povezuje vtičnik z vašim računom FastComments. Staging spletno mesto naloži iste niti komentarjev kot produkcija, ker vtičnik vsako nit identificira po ID-ju WordPress objave.

Od različice 3.20.0 vtičnik zazna, da spletno mesto deluje na drugem naslovu, kot tistega, na katerem je bilo povezano. Preneha sinhronizirati komentarje in uporabnike na tem mestu ter v WordPress skrbniškem vmesniku prikaže obvestilo s tremi možnostmi:

- `This is a copy`: sinhronizacija ostane izklopljena, komentarji pa so na tem mestu samo za branje. Uporabite to za staging spletno mesto.
- `The site moved`: povezava se premakne na ta naslov in sinhronizacija se tu nadaljuje. Spletno mesto na starem naslovu preneha sinhronizirati.
- `This is a new site`: spletno mesto je odklopljeno od FastComments in nastavitev se začne znova. Komentarji v WordPress so ohranjeni.

Doktor skrbnik ne izbere, lahko obiskovalci staging spletnega mesta še vedno objavljajo komentarje, ti komentarji pa se pojavijo na produkcijskem spletnem mestu. Izjema je spletno mesto, kjer WordPress poroča o vrsti okolja, ki ni `production`. Komentarji so tam samo za branje, dokler ni izbrana možnost. Izberite `This is a copy` po vsakem kloniranju na nov staging naslov.

Če želite spletno mesto zaustaviti ne glede na njegov naslov, dodajte `define('FASTCOMMENTS_SAFE_MODE', true);` v njegovo datoteko `wp-config.php`. Sinhronizacija ostane izklopljena, komentarji pa samo za branje, dokler ta vrstica ni odstranjena.

#### Vzdevki domen

Če se spletno mesto odziva na dodatnih domenah, dodanih v Atomic pod zavihkom aplikacije `Domains` ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), kot je `www.example.com`, dodajte vsak vzdevek tudi na stran za konfiguracijo domen.