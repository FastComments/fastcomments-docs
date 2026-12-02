1. U WordPress administraciji WP Engine okruženja idite na `Plugins > Add Plugin`, pretražite `FastComments`, a zatim instalirajte i aktivirajte dodatak.
2. Kliknite `FastComments` u administracijskom izborniku i dovršite postavljanje.
3. Dodajte domenu stranice, te domenu `environmentname.wpenginepowered.com` svakog okruženja na kojem testirate, na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains).
4. Očistite predmemoriju stranice putem `WP Engine > Caching > Clear All Caches` u WordPress administraciji kako bi predmemorirane stranice učitale widget.
5. U WP Engine User Portalu uključite `Alternate cron` na stranici `Utilities` okruženja kako bi sinkronizacija komentara tekla prema rasporedu.