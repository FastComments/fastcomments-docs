Spletna mesta Kinsta uporabljajo standardni namestitveni program vtičnikov WordPress. MyKinsta lahko posodablja, aktivira in deaktivira vtičnike, ki so že nameščeni, nove vtičnike pa se namesti iz WordPressa.

#### Namestitev iz WordPressa

1. Prijavite se v nadzorno ploščo WordPress spletnega mesta.
2. Pojdite na `Plugins > Add New` in poiščite `FastComments`.
3. Kliknite `Install Now`, nato pa `Activate`.

Vtičnik lahko prenesete tudi s [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) in naložite prek `Plugins > Add New > Upload Plugin`.

FastComments ni na Kinstinem [seznamu prepovedanih in nezdružljivih vtičnikov](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/), zato Kinsta namestitve ne blokira.

#### Zagon nastavitve

Kliknite `FastComments` v levi navigaciji WordPressa in sledite korakom nastavitve. Nastavitev ustvari ali poveže vaš račun FastComments, vpraša, ali je račun gostovan v EU, in lahko naloži obstoječe komentarje WordPress. Koraki so opisani v [vodniku za WordPress](/guide-installation-wordpress.html).

Nastavitev zaženite v živem okolju, ki vsebuje trenutne komentarje spletnega mesta. Pred testiranjem na Kinstinem testnem (staging) okolju si oglejte `Staging Environments and Domains`.

#### Zahteve po omrežju

Vse zahteve, ki jih pošilja vtičnik, so odhodne HTTPS zahteve s strežnika Kinsta na `fastcomments.com`, oziroma na `eu.fastcomments.com` za račune v EU. REST poti vtičnika pod `/wp-json/fastcomments/v1/api/` uporabljajo skrbniške strani vtičnika in zahtevajo skrbnika. Niso potrebna nobena dohodna pravila požarnega zidu ali spremembe konfiguracije Kinsta.