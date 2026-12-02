V okolju Pantheon je mogoče kodo dodajati ali spreminjati le v okolju Dev (in v okoljih Multidev). Okolji Test in Live prejemata kodo prek namestitev (deploy), njuna koda pa je samo za branje. Namestitev vtičnika iz nadzorne plošče WordPress deluje le v okolju Dev v načinu povezave SFTP. Če WordPress zahteva FTP poverilnice, je okolje ali način povezave napačen.

#### Namestitev v okolje Dev

1. V Pantheon Site Dashboard odprite zavihek `Dev`, izberite `Code` in nastavite način povezave na `SFTP`.
2. Kliknite `Site Admin`, da odprete nadzorno ploščo WordPress okolja Dev.
3. Pojdite na `Plugins > Add New`, poiščite `FastComments` in kliknite `Install Now`.
4. Vrnite se v Site Dashboard, preglejte čakajoče spremembe, vnesite sporočilo commit in kliknite `Commit`.

Vtičnik je na voljo tudi na [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Spletne strani, ki temeljijo na Pantheonovem upstream `wordpress-composer-managed`, vtičnike namestijo s Composerjem, iz zrcala WordPress.org, konfiguriranega v datoteki `composer.json` strani (WPackagist ali WP Packages).

#### Namestitev v okolji Test in Live

1. Odprite zavihek `Test`, izberite `Deploys` in kliknite `Deploy Code from Development to Test Environment`.
2. Odprite zavihek `Live`, izberite `Deploys` in kliknite `Deploy Code from Test to Live Environment`.

Aktivacija vtičnika je shranjena v podatkovni bazi, vsako okolje pa ima svojo podatkovno bazo. Vtičnik aktivirajte v vsakem okolju, kjer želite FastComments, prek `Plugins` v nadzorni plošči WordPress tistega okolja.

Isti koraki s Terminusom:

[inline-code-attrs-start title = 'Namestitev in namestitev s Terminusom'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Izvedba nastavitve v okolju Live

Kliknite `FastComments` v levi navigaciji WordPress na spletni strani Live in sledite korakom nastavitve. Podatkovna baza Live vsebuje trenutne komentarje strani, zato tam izvedite nastavitev, da jih naložite v FastComments. Nastavitev je opisana v [vodniku za WordPress](/guide-installation-wordpress.html).

#### Zahteve glede omrežja

Vse zahteve, ki jih izvede vtičnik, so odhodne zahteve HTTPS iz Pantheona na `fastcomments.com` oz. na `eu.fastcomments.com` za račune EU. REST poti vtičnika pod `/wp-json/fastcomments/v1/api/` uporabljajo skrbniške strani vtičnika in zahtevajo skrbnika.