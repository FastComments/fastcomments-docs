Kinsta stranice koriste standardni WordPress instalator dodataka. MyKinsta može ažurirati, aktivirati i deaktivirati već instalirane dodatke, ali se novi dodaci instaliraju iz WordPressa.

#### Instalacija iz WordPressa

1. Prijavite se na WordPress nadzornu ploču stranice.
2. Idite na `Plugins > Add New` i pretražite `FastComments`.
3. Kliknite `Install Now`, a zatim `Activate`.

Dodatak se također može preuzeti s [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) i učitati putem `Plugins > Add New > Upload Plugin`.

FastComments nije na Kinstinom [popisu zabranjenih i nekompatibilnih dodataka](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/), pa Kinsta ne blokira instalaciju.

#### Pokretanje postavljanja

Kliknite `FastComments` u lijevoj navigaciji WordPressa i slijedite korake postavljanja. Postavljanje stvara ili povezuje vaš FastComments račun, pita je li račun hostiran u EU-u i može učitati postojeće WordPress komentare. Koraci su opisani u [vodiču za WordPress](/guide-installation-wordpress.html).

Pokrenite postavljanje na produkcijskom okruženju, koje sadrži trenutne komentare stranice. Pogledajte `Staging Environments and Domains` prije testiranja na Kinsta staging okruženju.

#### Mrežni zahtjevi

Svi zahtjevi koje dodatak šalje su odlazni HTTPS zahtjevi s Kinsta poslužitelja na `fastcomments.com`, odnosno na `eu.fastcomments.com` za EU račune. REST rute dodatka pod `/wp-json/fastcomments/v1/api/` koriste se na administracijskim stranicama dodatka i zahtijevaju administratora. Nisu potrebna nikakva ulazna pravila vatrozida niti promjene Kinsta konfiguracije.