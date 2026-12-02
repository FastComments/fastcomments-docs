FastComments vidžet se učitava samo na domenima navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg naloga. Dodajte svaki domen na kojem se sajt otvara, uključujući produkcijske, staging i preview hostove.

#### Preview URL-ovi

Aplikacija bez primarnog domena se u preview režimu servira na `*.pressdns.com` poddomenu, i svo keširanje je onemogućeno na preview URL-ovima ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Da biste testirali FastComments na preview URL-u, dodajte taj host na stranicu za konfiguraciju domena.

#### Staging Sajtovi

Pagely staging sajt je zasebna aplikacija sa sopstvenim primarnim domenom, obično poddomenom kao što je `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Dodajte staging domen na stranicu za konfiguraciju domena.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopira i fajlove i bazu podataka, tako da staging sajt kloniran iz produkcije zadržava podešavanja FastComments plugina. Staging sajt tada koristi isti FastComments nalog i učitava iste niti komentara kao produkcija, jer plugin identifikuje svaku nit preko WordPress ID-a objave. Komentari objavljeni na stagingu pojavljuju se na produkcijskom sajtu. Uklonite test komentare sa FastComments stranice za moderaciju nakon testiranja.

Kopirana baza podataka takođe sadrži token koji povezuje plugin sa FastComments, tako da staging sajt pokreće sopstvenu sinhronizaciju komentara sa istim nalogom. Deaktivirajte plugin na stagingu kada se ne testira. Deaktivacija uklanja token iz staging baze podataka i zaustavlja sinhronizaciju tamo. To ne menja produkcijski sajt.

#### Alijasi Domena

Ako sajt odgovara na dodatne domene dodate u Atomic-u pod `Domains` tabom aplikacije ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), kao što je `www.example.com`, dodajte i svaki alias na stranici za konfiguraciju domena.