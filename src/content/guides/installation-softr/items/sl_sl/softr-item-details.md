Ti koraki veljajo za Softr Classic aplikacije.

Bloka Item Details prikaže vsak zapis na isti strani. Zapis je izbran prek URL-ja, na primer `https://yourapp.softr.app/item-details?recordId=XXXXX`. En blok Custom Code na tej strani streže vsem zapisom, koda pa uporabi ID zapisa za identifikacijo niti komentarjev.

1. Odprite stran, ki vsebuje blok Item Details, v Softr Studiu.
2. Dodajte blok pod blok Item Details in izberite `Static`, nato `Custom code`.
3. Odprite nastavitve bloka in prilepite naslednjo kodo:

[inline-code-attrs-start title = 'FastComments koda za Softr Item Details'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URL-ji se končajo z /r/ in ID-jem zapisa.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Brez zapisa ni niti za prikaz.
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

Zamenjajte `demo` s svojim tenant ID-jem, ki je prikazan na [strani kode računa](https://fastcomments.com/auth/my-account/get-acct-code).

Objavite aplikacijo in nato odprite dva zapisa s svojega seznama. Vsak zapis ima svojo nit komentarjev.

#### URL-ji zapisov

Softr dokumentira dve obliki URL-ja za zapis: parameter poizvedbe `recordId` in SEO obliko `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Koda prebere ID zapisa iz katerekoli oblike.

Če URL ne vsebuje ID-ja zapisa, koda ne prikaže pripomočka.

#### Uporaba več strani Item Details

Nit je identificirana z ID-jem zapisa in ne s stranjo. Če dve strani Item Details prikazujeta isti zapis, obe prikazujeta iste komentarje. Da ohranite niti ločene, spremenite predpono `softr-record-` na eni od strani. Za podrobnosti glejte [URL ID](/guide-customizations-and-configuration.html#url-id).