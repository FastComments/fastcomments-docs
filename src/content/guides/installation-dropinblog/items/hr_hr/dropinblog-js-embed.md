Pametni isječak radi na stranicama koje dodaju DropInBlog putem njegovog JS ugrađivanja, odnosno `Blog Script` i `Blog Container` iz `Code & Layout` u DropInBlog-u. To je preporučena metoda, jer DropInBlog postavlja odjeljak s komentarima izravno nakon sadržaja objave.

Stranica koja koristi JS ugrađivanje umjesto toga može dodati FastComments kod na vlastitu stranicu, uz DropInBlog kod. Koristite ovo kada odjeljak s komentarima treba biti smješten izvan blog spremnika, na primjer u dijelu izgleda stranice koji DropInBlog ne prikazuje. Ne koristite obje metode, jer će se odjeljak s komentarima dodati dvaput.

DropInBlog prikazuje popis objava i svaku objavu na istoj stranici, a objavu otvara dodavanjem `?p=` i sluga objave u adresu. Sljedeći kod učitava odjeljak s komentarima samo kada adresa sadrži `?p=`, tako da popis objava i stranice kategorija ne prikazuju jedan. Ako blog koristi DropInBlog-ov SEO Supercharger za čiste URL-ove objava, adrese ne sadrže `?p=`, pa umjesto toga koristite Pametni isječak.

Zalijepite kod u HTML blog stranice, izravno nakon `Blog Container`:

[inline-code-attrs-start title = 'DropInBlog JS ugrađivanje s FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

Prvi redak je `Blog Container` koji je već na stranici. `Blog Script` iz DropInBlog-a ostavite gdje jest.

Ovom metodom odjeljak s komentarima pojavljuje se ispod svega što DropInBlog prikazuje za objavu, uključujući poveznicu `Back to Blog` i povezane objave. Da biste ga prikazali izravno nakon sadržaja objave, koristite Pametni isječak.