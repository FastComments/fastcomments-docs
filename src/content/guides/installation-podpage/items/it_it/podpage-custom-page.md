1. Nella dashboard di Podpage, vai su `Pages` e apri la pagina personalizzata che deve contenere i commenti. Per creare una nuova pagina, vai su `Pages` > `Add Custom Page` e inserisci un `Page Title`.
2. Nell'editor del contenuto della pagina, clicca sul pulsante `<>` per passare alla visualizzazione del sorgente HTML.
3. Incolla il seguente codice nel punto in cui devono apparire i commenti, ad esempio dopo l'ultimo paragrafo della pagina:

[code-example-start config = {}; title = 'Codice FastComments per Podpage'; code-example-end]

4. Clicca su `Save`.
5. Visualizza la pagina sul tuo sito web per confermare che il widget dei commenti appare.

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. Se il tenant ID nello snippet è `demo`, effettua l'accesso e ricarica questa pagina, oppure sostituisci `demo` con il tuo tenant ID.

Se `Draft Mode` è attivo nell'editor della pagina, le modifiche a una pagina esistente vengono salvate in una bozza. Clicca su `Publish` per renderle visibili ai visitatori.

Lo snippet contiene sia l'elemento in cui il widget viene renderizzato sia lo script che lo carica. Non è necessario aggiungere nulla al campo `Custom Javascript Code` della pagina, né al pannello `Custom Code` a livello di sito in `Design` > `Advanced Design`.