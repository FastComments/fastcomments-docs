Zalijepite sljedeći kod u datoteku na mjesto gdje pripada sekcija s komentarima, na primjer neposredno prije zatvarajuće `</body>` oznake:

[inline-code-attrs-start title = 'Neocities FastComments kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Kada ste prijavljeni u FastComments, isječak sadrži vaš tenant ID umjesto `demo`. Ako i dalje prikazuje `tenantId: 'demo'`, prijavite se i ponovno učitajte ovu stranicu ili zamijenite `demo` svojim tenant ID-om.

`<div>` je spremnik u koji se widget renderira. Da biste postavili sekciju s komentarima drugdje na stranici, premjestite `<div>` i zadržite dvije `<script>` oznake nakon njega.