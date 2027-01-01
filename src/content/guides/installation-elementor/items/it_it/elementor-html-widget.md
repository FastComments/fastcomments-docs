Il widget HTML di Elementor accetta HTML, CSS e JavaScript ed è incluso nel plugin gratuito di Elementor ([HTML widget](https://elementor.com/help/html-widget/)). Usalo per aggiungere commenti a una singola pagina, come una landing page, senza il plugin FastComments.

Per impostazione predefinita, solo gli amministratori possono utilizzare il widget HTML. Questo può essere modificato nel Role Manager di Elementor.

1. Apri la pagina nell'editor di Elementor.
2. Trascina il widget `HTML` dal pannello dei widget nella posizione in cui devono apparire i commenti.
3. Incolla il seguente codice nel campo `HTML Code`:

[code-example-start config = {}; title = 'Codice FastComments per Elementor'; code-example-end]

Pubblica la pagina, oppure aggiornala se è già pubblicata.

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. Se il tenant ID nello snippet è `demo`, effettua l'accesso e ricarica questa pagina, oppure sostituisci `demo` con [il tuo tenant ID](https://fastcomments.com/auth/my-account/get-acct-code).

#### Thread di Commenti

Lo snippet identifica il thread di commenti tramite l'URL della pagina, quindi lo stesso codice può essere incollato in più pagine e ogni pagina avrà il proprio thread. Per mantenere il thread quando l'URL cambia, imposta un [URL ID](/guide-customizations-and-configuration.html#url-id) nella configurazione, con un valore diverso per ogni pagina.

#### Usa un Metodo per Pagina

Il widget HTML non rimuove la sezione dei commenti di WordPress. Se la pagina mostra anche la sezione dei commenti di WordPress, disattiva `Allow Comments` nelle impostazioni della pagina.

Non aggiungere lo snippet agli articoli che mostrano i commenti tramite il plugin FastComments. Il plugin identifica i thread tramite l'ID dell'articolo WordPress, mentre lo snippet tramite l'URL della pagina, quindi i due mostrerebbero thread diversi. La sincronizzazione pianificata del plugin non copia nel database WordPress i commenti pubblicati tramite lo snippet.