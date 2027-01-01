Namestitev zaženite v produkcijskem okolju, ker njegova podatkovna baza vsebuje trenutne komentarje spletnega mesta.

V skrbniškem vmesniku WordPress kliknite `FastComments` v meniju. Namestitev zahteva uporabnika z zmožnostjo `manage_options`, na primer skrbnika. Vpraša, ali je vaš račun v EU, poveže spletno mesto z računom FastComments in lahko naloži obstoječe komentarje WordPress spletnega mesta. Stran za namestitev pustite odprto, dokler nalaganje ne konča. Vsak korak namestitve je opisan v [vodniku za WordPress](/guide-installation-wordpress.html).

Če spletno mesto še ni bilo objavljeno, nastavite njegovo domeno po meri kot primarno domeno, preden zaženete namestitev. Vtičnik zapiše naslov spletnega mesta ob povezavi, kasnejša sprememba naslova pa ustavi sinhronizacijo, dokler je skrbnik ne potrdi. Glejte [Okolja in sinhronizacija podatkov](#wordpress-vip-environments).

#### Izvorni komentarji WordPress

Po zaključeni namestitvi je pripomoček FastComments prikazan namesto oddelka za komentarje teme. Zahteve na `wp-comments-post.php` in ustvarjanje komentarjev prek WordPress REST API-ja so zavrnjene z odgovorom `403`. Komentarji se moderirajo v FastComments, postavka `Comments` v skrbniškem meniju WordPress pa je zamenjana s `FastComments`.

Vtičniki za neželeno pošto, ki filtrirajo izvorni obrazec za komentarje WordPress, kot je Akismet, ne preverjajo komentarjev, objavljenih prek FastComments. FastComments ima lastno [zaznavanje neželene pošte](/guide-moderation.html#spam-detection).

Objava z izklopljeno možnostjo `Allow comments` v WordPress prikaže obstoječe komentarje samo za branje, če tema za to objavo izpiše svojo predlogo komentarjev.