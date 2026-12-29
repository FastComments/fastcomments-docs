Smart Snippet radi na sajtovima koji dodaju DropInBlog putem njegovog JS ugrađivanja (embed), odnosno `Blog Script` i `Blog Container` iz `Code & Layout` sekcije u DropInBlog-u. Ovo je preporučeni metod, jer DropInBlog postavlja sekciju za komentare direktno nakon sadržaja objave.

Sajt koji koristi JS ugrađivanje umesto toga može da doda FastComments kod na svoju stranicu, pored DropInBlog koda. Koristite ovo kada sekcija za komentare treba da bude smeštena van blog kontejnera, na primer u delu rasporeda stranice koji DropInBlog ne renderuje. Ne koristite oba metoda, inače će sekcija za komentare biti dodata dva puta.

DropInBlog prikazuje listu objava i svaku objavu na istoj stranici, a objavu otvara dodavanjem `?p=` i slug-a objave u adresu. Sledeći kod učitava sekciju za komentare samo kada adresa sadrži `?p=`, tako da lista objava i stranice kategorija ne prikazuju jednu. Ako blog koristi DropInBlog-ov SEO Supercharger za čiste URL-ove objava, adrese ne sadrže `?p=`, pa umesto toga koristite Smart Snippet.

Nalepite kod u HTML stranice bloga, direktno nakon `Blog Container`-a:

[inline-code-attrs-start title = 'DropInBlog JS Embed Sa FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Prvi red je `Blog Container` koji se već nalazi na stranici. Zadržite `Blog Script` iz DropInBlog-a tamo gde jeste.

Ovim metodom sekcija za komentare pojavljuje se ispod svega što DropInBlog renderuje za objavu, uključujući link `Back to Blog` i srodne objave. Da biste je prikazali direktno nakon sadržaja objave, koristite Smart Snippet.