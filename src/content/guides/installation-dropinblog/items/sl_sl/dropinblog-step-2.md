Odpre se urejevalnik odrezkov. Nad območjem vsebine izberite `Code View`, nato prilepite naslednjo kodo v območje vsebine:

[inline-code-attrs-start title = 'DropInBlog FastComments pametni odrezek'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ko ste prijavljeni v FastComments, odrezek vsebuje vaš ID najemnika namesto `demo`. Če še vedno prikazuje `tenantId: 'demo'`, se prijavite in ponovno naložite to stran, ali pa zamenjajte `demo` z vašim ID-jem najemnika.

Pod `Snippet Name` na desni strani vnesite ime, na primer `FastComments`. Ime je prikazano samo znotraj DropInBlog. Pustite `Active` vklopljeno.

<div class="screenshot white-bg">
    <div class="title">Koda FastComments v urejevalniku odrezkov</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="Koda FastComments prilepena v Code View urejevalnika pametnih odrezkov DropInBlog" />
</div>

Ko je odrezek shranjen, urejevalnik preoblikuje kodo in doda `<br>` znotraj `<div>`. To ne vpliva na odsek za komentarje.