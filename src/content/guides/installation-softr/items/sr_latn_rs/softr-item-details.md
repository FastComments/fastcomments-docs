Ovi koraci važe za Softr Classic aplikacije.

Item Details blok prikazuje svaki zapis na istoj stranici. Zapis se bira putem URL-a, na primer `https://yourapp.softr.app/item-details?recordId=XXXXX`. Jedan Custom Code blok na toj stranici opslužuje sve zapise, a kod koristi ID zapisa da identifikuje nit komentara.

1. Otvorite stranicu koja sadrži Item Details blok u Softr Studiju.
2. Dodajte blok ispod Item Details bloka i izaberite `Static`, a zatim `Custom code`.
3. Otvorite podešavanja bloka i nalepite sledeći kod:

[inline-code-attrs-start title = 'FastComments Softr Item Details kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URL-ovi se završavaju sa /r/ iza kojeg sledi ID zapisa.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Bez zapisa nema niti koju treba prikazati.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

Zamenite `demo` svojim tenant ID-jem, koji je prikazan na [stranici koda naloga](https://fastcomments.com/auth/my-account/get-acct-code).

Objavite aplikaciju, a zatim otvorite dva zapisa sa vaše liste. Svaki zapis ima svoju nit komentara.

#### URL-ovi zapisa

Softr dokumentuje dva oblika URL-a za zapis: query parametar `recordId` i SEO oblik `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Kod čita ID zapisa iz bilo kog od ta dva oblika.

Ako URL ne sadrži ID zapisa, kod ne renderuje vidžet.

#### Korišćenje više Item Details stranica

Nit se identifikuje pomoću ID-a zapisa, a ne stranice. Ako dve Item Details stranice prikazuju isti zapis, obe prikazuju iste komentare. Da biste niti održali odvojenim, promenite prefiks `softr-record-` na jednoj od stranica. Pogledajte [URL ID](/guide-customizations-and-configuration.html#url-id) za detalje.