Nalepite sledeći kod u datoteku na mestu gde sekcija za komentare treba da bude, na primer neposredno pre završne `</body>` oznake:

[inline-code-attrs-start title = 'FastComments kod za Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Kada ste prijavljeni na FastComments, isečak koda sadrži vaš tenant ID umesto `demo`. Ako i dalje prikazuje `tenantId: 'demo'`, prijavite se i ponovo učitajte ovu stranicu, ili zamenite `demo` svojim tenant ID-om.

`<div>` je kontejner u koji se widget prikazuje. Da biste postavili sekciju za komentare na drugo mesto na stranici, premestite `<div>` i zadržite dve `<script>` oznake nakon njega.