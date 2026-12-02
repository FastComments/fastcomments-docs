U WordPress admin panelu idite na `Plugins > Add Plugin`, pretražite `FastComments`, kliknite `Install Now`, a zatim `Activate`. Plugin se takođe može preuzeti sa [wordpress.org](https://wordpress.org/plugins/fastcomments/) i otpremiti putem `Plugins > Add Plugin > Upload Plugin`.

Nakon aktivacije kliknite `FastComments` u admin meniju. Podešavanje pita da li je vaš nalog u EU, povezuje sajt sa FastComments nalogom i može da otpremi postojeće WordPress komentare sajta. Držite stranicu za podešavanje otvorenom dok otpremanje ne završi. Svaki korak podešavanja, kao i moderacija, notifikacije i SSO, opisani su u [WordPress vodiču](/guide-installation-wordpress.html).

#### WP Engine politike za pluginove

FastComments nije na WP Engine listi [zabranjenih pluginova](https://wpengine.com/support/disallowed-plugins/). WP Engine navodi da je ova lista jedini izvor istine za zabranjene pluginove.

#### Mrežni zahtevi

Sva komunikacija između plugina i FastComments je odlazeći HTTPS sa WordPress servera ka `fastcomments.com`, odnosno `eu.fastcomments.com` za EU naloge. Komentari se sinhronizuju nazad u WordPress tako što WordPress server anketira FastComments, tako da FastComments ne otvara dolazeće konekcije ka sajtu.

Stranica za podešavanje plugina poziva admin-only REST API rute na sajtu pod `/wp-json/fastcomments/v1/api/`, zahtevane kao `/index.php?rest_route=/fastcomments/v1/api/...`. Ove rute prihvataju samo zahteve od prijavljenih administratora.