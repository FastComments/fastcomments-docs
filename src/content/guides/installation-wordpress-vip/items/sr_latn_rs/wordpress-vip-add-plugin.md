Na WordPress VIP-u, plugini se ne mogu instalirati, ažurirati niti obrisati iz WordPress admina. Dodaju se tako što se njihovi fajlovi komituju u `/plugins` direktorijum wpcomvip GitHub repozitorijuma aplikacije ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP traži poseban pull request za svaki plugin.

Svaki environment se deployuje sa jedne grane repozitorijuma. Grana je prikazana u VIP Dashboard-u pod `Code > Repository Management` za izabrani environment. U sledećim komandama, zamenite `<repository>` imenom repozitorijuma i `<non-production-branch>` granom koja se deployuje na non-production environment:

[inline-code-attrs-start title = 'Dodavanje FastComments plugina'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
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

Arhiva je trenutno izdanje sa [wordpress.org](https://wordpress.org/plugins/fastcomments/). Raspakuje se u `plugins/fastcomments`, a glavni fajl plugina je `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Otvorite pull request sa `add/fastcomments` prema non-production grani. Njegovim spajanjem kod se deployuje na taj environment. Nakon testiranja, otvorite drugi pull request sa `add/fastcomments` prema grani koja se deployuje na production.

Ovi koraci važe za environmente koji koriste Default Deployment. Environment koji koristi Custom Deployment deployuje kod iz drugog repozitorijuma. U tom slučaju, dodajte plugin u `/plugins` direktorijum tamo.

#### Filesystem

Aplikacioni kontejneri na WordPress VIP-u su read-only, i plugini koji upisuju fajlove na lokalni filesystem ne rade bez izmena ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). FastComments plugin ne upisuje fajlove. Svoja podešavanja čuva kao WordPress opcije, a stanje sinhronizacije u dve tabele baze podataka, `fastcomments_comment_ids` i `fastcomments_event_ids`, sa prefiksom tabela sajta.

#### Outbound Requests

Sva komunikacija između plugina i FastComments je outbound HTTPS sa WordPress servera ka `fastcomments.com`, odnosno `eu.fastcomments.com` za EU naloge, preko WordPress HTTP API-ja. FastComments ne otvara inbound konekcije ka sajtu.

Plugin šalje ove zahteve tokom podešavanja, kada se sinhronizacija izvršava, kada administrator koristi podešavanja sinhronizacije i SSO plugina, i, kada je SSO omogućen, kada se WordPress korisnik kreira ili menja. Ne šalje zahteve ka FastComments tokom prikazivanja objave. Pregledač posetioca učitava komentare.