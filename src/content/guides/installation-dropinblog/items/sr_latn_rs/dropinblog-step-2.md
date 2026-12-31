Otvara se uređivač isečka. Iznad oblasti za sadržaj izaberite `Code View`, a zatim nalepite sledeći kod u oblast za sadržaj:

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

Kada ste prijavljeni na FastComments, isečak sadrži vaš tenant ID umesto `demo`. Ako i dalje prikazuje `tenantId: 'demo'`, prijavite se i osvežite ovu stranicu, ili zamenite `demo` svojim tenant ID-jem.

U polje `Snippet Name` desno unesite naziv, na primer `FastComments`. Naziv se prikazuje samo unutar DropInBlog-a. Ostavite opciju `Active` uključenom.

<div class="screenshot white-bg">
    <div class="title">FastComments kod u uređivaču isečka</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="FastComments kod nalepen u Code View uređivača DropInBlog Smart Snippet-a" />
</div>

Kada se isečak sačuva, uređivač ponovo formatira kod i dodaje `<br>` unutar `<div>`. To ne utiče na sekciju za komentare.