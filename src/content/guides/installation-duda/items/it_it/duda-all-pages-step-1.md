Un widget HTML posizionato nell'header o nel footer di un sito Duda appare su tutte le pagine del sito.

Apri il sito nell'editor Duda. Nel pannello laterale, clicca `Add`, poi clicca `Elements`. Cerca `HTML`, quindi trascina il widget HTML in una riga o colonna del footer del sito.

Fai clic destro sul widget e seleziona `Edit Content`. In modalità flex o Editor 2.0, apri l'editor dei contenuti dal menu flottante del widget. Incolla il seguente codice nell'editor dei contenuti:

[code-example-start config = {}; title = 'Codice FastComments per Duda su tutte le pagine'; code-example-end]

Pubblica il sito. Ogni pagina ha il proprio thread di commenti, perché il widget identifica il thread tramite l'URL della pagina.

Il widget appare anche nelle pagine in cui i commenti non sono desiderati, come una pagina di contatto. Per mostrare i commenti solo su pagine selezionate, usa invece il metodo della [pagina specifica](#duda-page-step-1).