Uređivač isječka se otvara. Iznad područja sadržaja odaberite `Code View`, a zatim zalijepite sljedeći kod u područje sadržaja:

[inline-code-attrs-start title = 'DropInBlog FastComments Smart Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

Kada ste prijavljeni u FastComments, isječak sadrži vaš tenant ID umjesto `demo`. Ako i dalje prikazuje `tenantId: 'demo'`, prijavite se i ponovno učitajte ovu stranicu ili zamijenite `demo` svojim tenant ID-om.

U polje `Snippet Name` desno unesite naziv, npr. `FastComments`. Naziv se prikazuje samo unutar DropInBlog-a. Ostavite opciju `Active` uključenom.

<div class="screenshot white-bg">
    <div class="title">FastComments kod u uređivaču isječaka</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="FastComments kod zalijepljen u Code View uređivača DropInBlog Smart Snippet" />
</div>

Kada se isječak spremi, uređivač ponovno formatira kod i dodaje `<br>` unutar `<div>`. To ne utječe na odjeljak s komentarima.