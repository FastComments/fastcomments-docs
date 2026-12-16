Lo stesso codice può essere incollato invariato in ogni pagina che necessita di commenti. Ogni pagina ha il proprio thread di commenti, identificato dall'indirizzo della pagina.

Neocities serve un file HTML senza la sua estensione `.html` e reindirizza `/about.html` a `/about`. Una pagina ha quindi un solo indirizzo e un solo thread.

Neocities non ha template di pagina, quindi il codice viene aggiunto separatamente a ogni file HTML. Un sito costruito con un generatore di siti statici e caricato su Neocities può inserire il codice una sola volta nel file di layout del generatore.

## Mantenere un Thread Quando un File Viene Rinominato

Rinominare o spostare un file cambia l'indirizzo della pagina. La pagina mostrerà quindi un nuovo thread vuoto, e i commenti esistenti rimarranno collegati al vecchio indirizzo.

Per mantenere i commenti collegati a una pagina indipendentemente dal nome del file, imposta un `urlId` fisso:

[inline-code-attrs-start title = 'Codice FastComments per Neocities con un urlId Fisso'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Usa un `urlId` diverso su ogni pagina. Le pagine che usano lo stesso `urlId` mostrano lo stesso thread. Vedi [Come i Commenti sono Collegati a Pagine e Articoli](/guide-customizations-and-configuration.html#url-id) per i dettagli.