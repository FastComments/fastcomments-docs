Prilepite naslednjo kodo v datoteko na mesto, kjer pripada razdelku s komentarji, na primer neposredno pred zaključno oznako `</body>`:

[inline-code-attrs-start title = 'Neocities FastComments koda'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Ko ste prijavljeni v FastComments, izrezek vsebuje vaš ID najemnika namesto `demo`. Če še vedno prikazuje `tenantId: 'demo'`, se prijavite in ponovno naložite to stran, ali pa zamenjajte `demo` z vašim ID-jem najemnika.

`<div>` je vsebnik, v katerega se izriše pripomoček. Če želite razdelek s komentarji postaviti drugam na stran, premaknite `<div>` in ohranite obe oznaki `<script>` za njim.