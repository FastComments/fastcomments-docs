Ovi se koraci primjenjuju na Softr Classic aplikacije.

Item Details blok prikazuje svaki zapis na istoj stranici. Zapis se odabire putem URL-a, na primjer `https://yourapp.softr.app/item-details?recordId=XXXXX`. Jedan Custom Code blok na toj stranici opslužuje sve zapise, a kod koristi ID zapisa za identifikaciju niti komentara.

1. Otvorite stranicu koja sadrži Item Details blok u Softr Studiju.
2. Dodajte blok ispod Item Details bloka i odaberite `Static`, a zatim `Custom code`.
3. Otvorite postavke bloka i zalijepite sljedeći kod:

[inline-code-attrs-start title = 'FastComments Softr Item Details kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URL-ovi završavaju s /r/ nakon čega slijedi ID zapisa.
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

Zamijenite `demo` svojim tenant ID-om, koji je prikazan na [stranici s kodom računa](https://fastcomments.com/auth/my-account/get-acct-code).

Objavite aplikaciju, a zatim otvorite dva zapisa s vašeg popisa. Svaki zapis ima svoju nit komentara.

#### URL-ovi zapisa

Softr dokumentira dva oblika URL-a za zapis: query parametar `recordId` i SEO oblik `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Kod čita ID zapisa iz bilo kojeg oblika.

Ako URL ne sadrži ID zapisa, kod ne prikazuje widget.

#### Korištenje više Item Details stranica

Nit se identificira pomoću ID-a zapisa, a ne stranice. Ako dvije Item Details stranice prikazuju isti zapis, obje prikazuju iste komentare. Da biste niti odvojili, promijenite prefiks `softr-record-` na jednoj od stranica. Detalje potražite u [URL ID](/guide-customizations-and-configuration.html#url-id).