FastComments widget učitava se samo na domenima navedenim na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg računa. Dodajte svaki domen na kojem se stranica otvara, uključujući produkcijske, staging i preview hostnameove.

#### Preview URL-ovi

Aplikacija bez primarnog domena u preview načinu rada poslužuje se na `*.pressdns.com` poddomenu, a sve predmemoriranje je onemogućeno na preview URL-ovima ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Da biste testirali FastComments na preview URL-u, dodajte taj hostname na stranicu za konfiguraciju domena.

#### Staging stranice

Pagely staging stranica je zasebna aplikacija sa svojim primarnim domenom, obično poddomenom poput `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Dodajte staging domen na stranicu za konfiguraciju domena.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopira i datoteke i bazu podataka, pa staging stranica klonirana iz produkcije zadržava postavke FastComments dodatka. Staging stranica tada koristi isti FastComments račun i učitava iste niti komentara kao produkcija, jer dodatak identificira svaku nit preko WordPress ID-a objave. Komentari objavljeni na stagingu pojavljuju se na produkcijskoj stranici. Nakon testiranja uklonite testne komentare s FastComments stranice za moderaciju.

Kopirana baza podataka također sadrži token koji povezuje dodatak s FastComments, pa staging stranica pokreće vlastitu sinkronizaciju komentara s istim računom. Deaktivirajte dodatak na stagingu kada se ne testira. Njegova deaktivacija uklanja token iz staging baze podataka i zaustavlja sinkronizaciju tamo. To ne mijenja produkcijsku stranicu.

#### Aliasni domeni

Ako se stranica odaziva na dodatne domene dodane u Atomicu pod karticom `Domains` aplikacije ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), poput `www.example.com`, dodajte i svaki alias na stranicu za konfiguraciju domena.