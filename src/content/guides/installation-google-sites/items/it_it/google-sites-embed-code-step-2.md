Incolla il seguente codice nella casella del codice di incorporamento, poi clicca **Avanti** e **Inserisci**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Codice FastComments per Google Sites'; code-example-end]

Modifica i due valori evidenziati per ogni pagina:

- `urlId` identifica il thread dei commenti. Usa un valore diverso su ogni pagina, ad esempio `'about-page'` o `'contact-page'`. Le pagine che usano lo stesso `urlId` mostrano lo stesso thread.
- `url` è l'indirizzo pubblicato della pagina. Viene usato per i link alla pagina, ad esempio nelle email di notifica.

Google Sites esegue il codice di incorporamento in un frame separato servito da un dominio Google, non sull'indirizzo della pagina del tuo sito. Senza `urlId`, il widget usa l'indirizzo di quel frame, che cambia tra i caricamenti delle pagine, quindi il thread non verrebbe più trovato. Imposta `urlId` in ogni incorporamento.