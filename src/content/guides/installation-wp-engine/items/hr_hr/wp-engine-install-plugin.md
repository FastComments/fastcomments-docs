U WordPress administraciji idite na `Plugins > Add Plugin`, pretražite `FastComments`, kliknite `Install Now`, a zatim `Activate`. Plugin se također može preuzeti s [wordpress.org](https://wordpress.org/plugins/fastcomments/) i učitati putem `Plugins > Add Plugin > Upload Plugin`.

Nakon aktivacije kliknite `FastComments` u administracijskom izborniku. Postavljanje pita je li vaš račun u EU, povezuje stranicu s FastComments računom i može učitati postojeće WordPress komentare stranice. Držite stranicu za postavljanje otvorenom dok učitavanje ne završi. Svaki korak postavljanja, kao i moderacija, obavijesti i SSO, opisani su u [WordPress vodiču](/guide-installation-wordpress.html).

#### WP Engine pravila o pluginovima

FastComments nije na WP Engineovom [popisu zabranjenih pluginova](https://wpengine.com/support/disallowed-plugins/). WP Engine navodi da je taj popis jedini izvor istine za zabranjene pluginove.

#### Mrežni zahtjevi

Sva komunikacija između plugina i FastComments je odlazni HTTPS s WordPress poslužitelja na `fastcomments.com`, odnosno `eu.fastcomments.com` za EU račune. Komentari se sinkroniziraju natrag u WordPress tako da WordPress poslužitelj polla FastComments, pa FastComments ne otvara dolazne veze prema stranici.

Stranica za postavljanje plugina poziva admin-only REST API rute na stranici pod `/wp-json/fastcomments/v1/api/`, zatražene kao `/index.php?rest_route=/fastcomments/v1/api/...`. Te rute prihvaćaju samo zahtjeve od prijavljenih administratora.