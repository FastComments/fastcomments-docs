Sajtovi na Kinsta koriste standardni WordPress instalator dodataka. MyKinsta može da ažurira, aktivira i deaktivira već instalirane dodatke, ali se novi dodaci instaliraju sa WordPress-a.

#### Instalacija sa WordPress-a

1. Prijavite se na WordPress kontrolnu tablu sajta.
2. Idite na `Plugins > Add New` i pretražite `FastComments`.
3. Kliknite `Install Now`, a zatim `Activate`.

Dodatak se takođe može preuzeti sa [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) i otpremiti preko `Plugins > Add New > Upload Plugin`.

FastComments se ne nalazi na Kinsta-inoj [listi zabranjenih i nekompatibilnih dodataka](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/), tako da Kinsta ne blokira instalaciju.

#### Pokretanje podešavanja

Kliknite na `FastComments` u levoj navigaciji WordPress-a i pratite korake podešavanja. Podešavanje kreira ili povezuje vaš FastComments nalog, pita da li je nalog hostovan u EU i može da otpremi postojeće WordPress komentare. Koraci su opisani u [WordPress vodiču](/guide-installation-wordpress.html).

Pokrenite podešavanje na produkcionom (live) okruženju, koje sadrži trenutne komentare sajta. Pogledajte `Staging Environments and Domains` pre testiranja na Kinsta staging okruženju.

#### Mrežni zahtevi

Svi zahtevi koje dodatak šalje su odlazni HTTPS zahtevi sa Kinsta servera ka `fastcomments.com`, odnosno ka `eu.fastcomments.com` za EU naloge. REST rute dodatka ispod `/wp-json/fastcomments/v1/api/` koriste se na administrativnim stranicama dodatka i zahtevaju administratora. Nisu potrebna nikakva pravila za dolazni saobraćaj na firewall-u niti izmene Kinsta konfiguracije.