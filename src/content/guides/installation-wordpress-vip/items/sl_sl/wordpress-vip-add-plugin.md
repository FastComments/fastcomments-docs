Na WordPress VIP vtičnikov ni mogoče namestiti, posodabljati ali brisati iz WordPress skrbniškega vmesnika. Dodajajo se z objavo njihovih datotek v imenik `/plugins` repozitorija wpcomvip aplikacije ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP zahteva ločen pull request za vsak vtičnik.

Vsako okolje se namešča iz ene veje repozitorija. Veja je prikazana v VIP Dashboard pod `Code > Repository Management` za izbrano okolje. V naslednjih ukazih zamenjajte `<repository>` z imenom repozitorija in `<non-production-branch>` z vejo, ki se namešča v neprodukcijsko okolje:

[inline-code-attrs-start title = 'Dodajanje vtičnika FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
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

Arhiv je trenutna izdaja s [wordpress.org](https://wordpress.org/plugins/fastcomments/). Razpakira se v `plugins/fastcomments`, glavna datoteka vtičnika pa je `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Odprite pull request iz `add/fastcomments` proti neprodukcijski veji. Njegovo združitev namesti kodo v to okolje. Po testiranju odprite drugi pull request iz `add/fastcomments` proti veji, ki se namešča v produkcijo.

Ti koraki veljajo za okolja, ki uporabljajo Default Deployment. Okolje, ki uporablja Custom Deployment, namešča kodo iz drugega repozitorija. V tem primeru dodajte vtičnik v imenik `/plugins` tam.

#### Datotečni sistem

Vsebniki aplikacij na WordPress VIP so samo za branje, vtičniki, ki zapisujejo datoteke v lokalni datotečni sistem, pa brez sprememb ne delujejo ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). Vtičnik FastComments ne zapisuje datotek. Svoje nastavitve shranjuje kot WordPress opcije, stanje sinhronizacije pa v dveh tabelah baze podatkov, `fastcomments_comment_ids` in `fastcomments_event_ids`, s predpono tabel spletnega mesta.

#### Odhodne zahteve

Vsa komunikacija med vtičnikom in FastComments je odhodna prek HTTPS s strežnika WordPress na `fastcomments.com`, oziroma `eu.fastcomments.com` za EU račune, prek WordPress HTTP API. FastComments ne odpira dohodnih povezav do spletnega mesta.

Vtičnik pošilja te zahteve med nastavitvijo, ko se izvaja sinhronizacija, ko skrbnik uporablja nastavitve sinhronizacije in SSO vtičnika ter, če je SSO omogočen, ko je WordPress uporabnik ustvarjen ali spremenjen. Med prikazom objave ne pošilja zahtev FastComments. Komentarje naloži brskalnik obiskovalca.