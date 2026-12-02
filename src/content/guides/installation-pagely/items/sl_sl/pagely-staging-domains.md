Widget FastComments se naloži samo na domenah, navedenih na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains) vašega računa. Dodajte vsako domeno, na kateri se spletna stran odpre, vključno s produkcijskimi, staging in predoglednimi imeni gostiteljev.

#### Predogledni URL-ji

Aplikacija brez primarne domene je v predoglednem načinu dosegljiva na poddomeni `*.pressdns.com`, vse predpomnjenje pa je na predoglednih URL-jih onemogočeno ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Če želite preizkusiti FastComments na predoglednem URL-ju, dodajte to ime gostitelja na stran za konfiguracijo domen.

#### Staging spletna mesta

Pagely staging spletno mesto je ločena aplikacija z lastno primarno domeno, običajno poddomeno, kot je `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Dodajte staging domeno na stran za konfiguracijo domen.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopira tako datoteke kot podatkovno bazo, zato staging spletno mesto, klonirano iz produkcije, ohrani nastavitve vtičnika FastComments. Staging spletno mesto nato uporablja isti račun FastComments in nalaga iste niti komentarjev kot produkcija, ker vtičnik vsako nit identificira po ID-ju WordPress objave. Komentarji, objavljeni na staging spletnem mestu, se pojavijo na produkcijskem spletnem mestu. Po testiranju odstranite testne komentarje s strani za moderacijo FastComments.

Kopirana podatkovna baza vsebuje tudi žeton, ki povezuje vtičnik s FastComments, zato staging spletno mesto izvaja lastno sinhronizacijo komentarjev z istim računom. Ko staging spletnega mesta ne testirate, deaktivirajte vtičnik. Deaktivacija odstrani žeton iz staging podatkovne baze in tam ustavi sinhronizacijo. Produkcijsko spletno mesto se pri tem ne spremeni.

#### Domenski vzdevki

Če se spletno mesto odziva na dodatnih domenah, dodanih v Atomic pod zavihkom `Domains` aplikacije ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), na primer `www.example.com`, dodajte vsak vzdevek tudi na stran za konfiguracijo domen.