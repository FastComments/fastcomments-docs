Na Pantheonu se kod može dodavati ili mijenjati samo u Dev okruženju (i Multidev okruženjima). Test i Live primaju kod putem deploymenata, a njihov je kod samo za čitanje. Instalacija plugin-a s WordPress nadzorne ploče radi samo na Dev u SFTP načinu povezivanja. Ako WordPress traži FTP vjerodajnice, okruženje ili način povezivanja su pogrešni.

#### Instalacija na Dev

1. U Pantheon Site Dashboard otvorite `Dev` karticu, odaberite `Code` i postavite način povezivanja na `SFTP`.
2. Kliknite `Site Admin` da otvorite WordPress nadzornu ploču Dev okruženja.
3. Idite na `Plugins > Add New`, pretražite `FastComments` i kliknite `Install Now`.
4. Vratite se u Site Dashboard, pregledajte promjene na čekanju, unesite poruku commit-a i kliknite `Commit`.

Plugin je dostupan i na [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Stranice temeljene na Pantheonovom `wordpress-composer-managed` upstreamu dodaju plugin-e pomoću Composer-a umjesto toga, iz WordPress.org zrcalnog poslužitelja konfiguriranog u `composer.json` stranice (WPackagist ili WP Packages).

#### Deploy na Test i Live

1. Otvorite `Test` karticu, odaberite `Deploys` i kliknite `Deploy Code from Development to Test Environment`.
2. Otvorite `Live` karticu, odaberite `Deploys` i kliknite `Deploy Code from Test to Live Environment`.

Aktivacija plugin-a pohranjuje se u bazu podataka, a svako okruženje ima svoju bazu podataka. Aktivirajte plugin u svakom okruženju u kojem želite FastComments, iz `Plugins` u WordPress nadzornoj ploči tog okruženja.

Isti koraci s Terminusom:

[inline-code-attrs-start title = 'Instalacija i deploy s Terminusom'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Pokretanje postavljanja na Live

Kliknite `FastComments` u WordPress lijevoj navigaciji Live stranice i slijedite korake postavljanja. Live baza podataka sadrži trenutne komentare stranice, pa tamo pokrenite postavljanje kako biste ih prenijeli u FastComments. Postavljanje je opisano u [WordPress vodiču](/guide-installation-wordpress.html).

#### Mrežni zahtjevi

Svi zahtjevi koje plugin šalje su odlazeći HTTPS zahtjevi s Pantheona na `fastcomments.com`, ili na `eu.fastcomments.com` za EU račune. REST rute plugin-a pod `/wp-json/fastcomments/v1/api/` koriste se na admin stranicama plugin-a i zahtijevaju administratora.