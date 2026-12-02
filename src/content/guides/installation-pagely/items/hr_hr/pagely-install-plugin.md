U WordPress administraciji idite na `Plugins > Add Plugin`, pretražite `FastComments`, kliknite `Install Now`, a zatim `Activate`. Dodatak se također može preuzeti s [wordpress.org](https://wordpress.org/plugins/fastcomments/) i učitati putem `Plugins > Add Plugin > Upload Plugin`.

Nakon aktivacije kliknite `FastComments` u administracijskom izborniku. Postavljanje pita je li vaš račun u EU, povezuje stranicu s FastComments računom i može učitati postojeće WordPress komentare stranice. Držite stranicu za postavljanje otvorenom dok učitavanje ne završi. Svaki korak postavljanja, kao i moderacija, obavijesti i SSO, opisani su u [WordPress vodiču](/guide-installation-wordpress.html).

#### Pagely Pravila za dodatke

FastComments nije na Pagelyjevom [popisu zabranjenih dodataka](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed).

Pagely [automatski ažurira WordPress dodatke](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), pa se nova izdanja FastComments dodatka instaliraju bez ručnih ažuriranja.

#### Mrežni zahtjevi

Sva komunikacija između dodatka i FastComments odvija se odlaznim HTTPS-om s WordPress poslužitelja na `fastcomments.com`, odnosno `eu.fastcomments.com` za EU račune. Komentari se sinkroniziraju natrag u WordPress tako što WordPress poslužitelj polla FastComments, pa FastComments ne otvara dolazne veze prema stranici. Pagely zahtijeva support ticket i unos IP allowliste u svoj WAF samo za [dolazne veze iz vanjskih sustava](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), pa za FastComments nije potrebno slanje zahtjeva Pagely podršci.