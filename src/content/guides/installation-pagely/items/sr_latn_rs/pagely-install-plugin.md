U WordPress admin panelu idite na `Plugins > Add Plugin`, pretražite `FastComments`, kliknite `Install Now`, a zatim `Activate`. Plugin se takođe može preuzeti sa [wordpress.org](https://wordpress.org/plugins/fastcomments/) i otpremiti putem `Plugins > Add Plugin > Upload Plugin`.

Nakon aktivacije, kliknite na `FastComments` u admin meniju. Podešavanje pita da li je vaš nalog u EU, povezuje sajt sa FastComments nalogom i može da otpremi postojeće WordPress komentare sajta. Držite stranicu za podešavanje otvorenom dok otpremanje ne završi. Svaki korak podešavanja, kao i moderacija, notifikacije i SSO, opisani su u [WordPress vodiču](/guide-installation-wordpress.html).

#### Pagely Plugin Policies

FastComments nije na Pagely-jevoj [listi zabranjenih pluginova](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed).

Pagely [automatski ažurira WordPress pluginove](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), tako da se nova izdanja FastComments plugina instaliraju bez ručnih ažuriranja.

#### Network Requirements

Sva komunikacija između plugina i FastComments je odlazeći HTTPS sa WordPress servera na `fastcomments.com`, ili `eu.fastcomments.com` za EU naloge. Komentari se sinhronizuju nazad u WordPress tako što WordPress server polluje FastComments, tako da FastComments ne otvara dolazeće konekcije ka sajtu. Pagely zahteva support ticket i IP allowlist unos u svom WAF-u samo za [dolazeće konekcije iz spoljnih sistema](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), tako da nije potreban zahtev Pagely podršci za FastComments.