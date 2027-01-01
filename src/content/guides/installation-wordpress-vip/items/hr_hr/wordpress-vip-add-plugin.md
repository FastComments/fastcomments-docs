Na WordPress VIP-u dodaci (pluginovi) ne mogu se instalirati, ažurirati niti brisati iz WordPress administracije. Dodaju se tako da se njihove datoteke commitaju u direktorij `/plugins` wpcomvip GitHub repozitorija aplikacije ([Dodavanje dodatka](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP traži zasebni pull request za svaki dodatak.

Svako okruženje se deploya s jedne grane repozitorija. Grana je prikazana u VIP Dashboardu pod `Code > Repository Management` za odabrano okruženje. U sljedećim naredbama zamijenite `<repository>` nazivom repozitorija, a `<non-production-branch>` granom koja se deploya u neprodukcijsko okruženje:

[inline-code-attrs-start title = 'Dodavanje FastComments dodatka'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

Arhiva je trenutno izdanje s [wordpress.org](https://wordpress.org/plugins/fastcomments/). Raspakirava se u `plugins/fastcomments`, a glavna datoteka dodatka je `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Otvorite pull request s grane `add/fastcomments` prema neprodukcijskoj grani. Njezinim spajanjem kod se deploya u to okruženje. Nakon testiranja otvorite drugi pull request s grane `add/fastcomments` prema grani koja se deploya u produkciju.

Ovi se koraci primjenjuju na okruženja koja koriste Default Deployment. Okruženje koje koristi Custom Deployment deploya kod iz drugog repozitorija. U tom slučaju dodajte dodatak u direktorij `/plugins` u tom repozitoriju.

#### Datotečni sustav

Kontejneri aplikacija na WordPress VIP-u su read-only, pa dodaci koji zapisuju datoteke na lokalni datotečni sustav ne rade bez izmjena ([Nekompatibilnosti dodataka](https://docs.wpvip.com/plugins/incompatibilities/)). FastComments dodatak ne zapisuje datoteke. Svoje postavke pohranjuje kao WordPress opcije, a stanje sinkronizacije u dvije tablice baze podataka, `fastcomments_comment_ids` i `fastcomments_event_ids`, s prefiksom tablica stranice.

#### Odlazni zahtjevi

Sva komunikacija između dodatka i FastCommentsa je odlazni HTTPS s WordPress poslužitelja na `fastcomments.com`, odnosno `eu.fastcomments.com` za EU račune, putem WordPress HTTP API-ja. FastComments ne otvara dolazne veze prema stranici.

Dodatak šalje ove zahtjeve tijekom postavljanja, kada se izvršava sinkronizacija, kada administrator koristi postavke sinkronizacije i SSO dodatka te, uz omogućen SSO, kada se WordPress korisnik stvori ili izmijeni. Ne šalje zahtjeve FastCommentsu tijekom prikazivanja objave. Komentare učitava preglednik posjetitelja.