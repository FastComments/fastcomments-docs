Questi passaggi si applicano alle app Softr Classic.

Un blocco Item Details mostra ogni record sulla stessa pagina. Il record viene selezionato tramite l'URL, ad esempio `https://yourapp.softr.app/item-details?recordId=XXXXX`. Un solo blocco Custom Code su quella pagina serve tutti i record, e il codice utilizza l'ID del record per identificare il thread di commenti.

1. Apri la pagina che contiene il blocco Item Details in Softr Studio.
2. Aggiungi un blocco sotto il blocco Item Details e seleziona `Static`, poi `Custom code`.
3. Apri le impostazioni del blocco e incolla il seguente codice:

[inline-code-attrs-start title = 'Codice FastComments per Item Details di Softr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Gli URL SEO di Softr terminano con /r/ seguito dall'ID del record.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Senza un record non c'è nessun thread da mostrare.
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

Sostituisci `demo` con il tuo tenant ID, che è mostrato nella [pagina del codice account](https://fastcomments.com/auth/my-account/get-acct-code).

Pubblica l'app, poi apri due record dalla tua lista. Ogni record ha il proprio thread di commenti.

#### URL dei record

Softr documenta due forme di URL per un record: il parametro di query `recordId`, e la forma SEO `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Il codice legge l'ID del record da entrambe le forme.

Se l'URL non contiene alcun ID di record, il codice non renderizza il widget.

#### Utilizzo di Diverse Pagine Item Details

Il thread è identificato dall'ID del record e non dalla pagina. Se due pagine Item Details mostrano lo stesso record, entrambe mostrano gli stessi commenti. Per mantenere i thread separati, modifica il prefisso `softr-record-` su una delle pagine. Vedi [URL ID](/guide-customizations-and-configuration.html#url-id) per i dettagli.