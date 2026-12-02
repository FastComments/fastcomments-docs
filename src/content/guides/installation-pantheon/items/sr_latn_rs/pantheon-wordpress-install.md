Na Pantheon-u, kod se može dodavati ili menjati samo na Dev okruženju (i Multidev okruženjima). Test i Live primaju kod kroz deploymenete, a njihov kod je read-only. Instalacija plugina sa WordPress dashboard-a radi samo na Dev-u u SFTP režimu konekcije. Ako WordPress traži FTP kredencijale, okruženje ili režim konekcije su pogrešni.

#### Instalacija na Dev-u

1. U Pantheon Site Dashboard-u, otvorite `Dev` tab, izaberite `Code`, i postavite režim konekcije na `SFTP`.
2. Kliknite `Site Admin` da otvorite WordPress dashboard Dev okruženja.
3. Idite na `Plugins > Add New`, pretražite `FastComments`, i kliknite `Install Now`.
4. Vratite se u Site Dashboard, pregledajte pending promene, unesite commit poruku, i kliknite `Commit`.

Plugin je takođe dostupan na [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Sajtovi zasnovani na Pantheon-ovom `wordpress-composer-managed` upstream-u dodaju plugin-e pomoću Composer-a, sa WordPress.org mirror-a konfigurisanog u `composer.json` sajta (WPackagist ili WP Packages).

#### Deploy na Test i Live

1. Otvorite `Test` tab, izaberite `Deploys`, i kliknite `Deploy Code from Development to Test Environment`.
2. Otvorite `Live` tab, izaberite `Deploys`, i kliknite `Deploy Code from Test to Live Environment`.

Aktivacija plugina se čuva u bazi podataka, a svako okruženje ima svoju bazu. Aktivirajte plugin na svakom okruženju na kom želite FastComments, iz `Plugins` u WordPress dashboard-u tog okruženja.

Isti koraci pomoću Terminus-a:

[inline-code-attrs-start title = 'Instalacija i Deploy pomoću Terminus-a'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Pokretanje Setup-a na Live-u

Kliknite `FastComments` u WordPress levoj navigaciji Live sajta i pratite korake setup-a. Live baza podataka sadrži trenutne komentare sajta, pa pokrenite setup tamo da ih otpremite na FastComments. Setup je opisan u [WordPress vodiču](/guide-installation-wordpress.html).

#### Mrežni zahtevi

Svi zahtevi koje plugin šalje su odlazeći HTTPS zahtevi sa Pantheon-a ka `fastcomments.com`, ili ka `eu.fastcomments.com` za EU naloge. REST rute plugina pod `/wp-json/fastcomments/v1/api/` koriste admin stranice plugina i zahtevaju administratora.