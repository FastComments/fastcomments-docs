Copia il seguente codice nel popup `Custom Code`:

[inline-code-attrs-start title = 'Snippet della lezione Teachable di FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Usa un valore diverso in ogni lezione.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // Un frame cross-origin non può leggere la pagina padre; mantieni i valori del frame.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Se lo snippet contiene `tenantId: 'demo'`, non hai effettuato l'accesso a FastComments. Accedi e copia di nuovo lo snippet, oppure sostituisci `demo` con il tuo tenant ID.

### Impostazione dell'ID della lezione

Modifica `my-course-lesson-1` con un valore univoco per la lezione, ad esempio il nome del corso seguito dal numero della lezione. Ogni lezione che utilizza lo stesso valore mostra lo stesso thread di commenti.

Lo snippet imposta `urlId` in modo esplicito invece di ricavarlo dall'indirizzo della pagina. Questo mantiene separato il thread di commenti di ogni lezione, sia che Teachable renda il blocco Custom Code direttamente nella pagina della lezione sia all'interno di un frame. I valori `url` e `pageTitle`, utilizzati per collegare i commenti nelle email di notifica e negli strumenti di moderazione alla lezione, vengono letti dalla pagina della lezione quando il browser lo consente.

Una volta incollato il codice, fai clic su `Save`.