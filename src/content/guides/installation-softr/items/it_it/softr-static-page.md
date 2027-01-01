Questi passaggi si applicano alle app Softr Classic.

1. Apri l'app in Softr Studio e vai alla pagina che deve contenere i commenti.
2. Aggiungi un blocco e seleziona `Static`, poi `Custom code`.
3. Apri le impostazioni del blocco e incolla il seguente codice:

[code-example-start config = {}; title = 'Codice FastComments per Softr'; code-example-end]

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. Se il tenant ID nello snippet è `demo`, effettua l'accesso e ricarica questa pagina, oppure sostituisci `demo` con il tuo tenant ID.

Fai clic su `Preview` per controllare la pagina, poi pubblica l'app.

Il widget identifica il thread di commenti tramite l'URL della pagina, quindi lo stesso codice può essere aggiunto a diverse pagine statiche e ogni pagina avrà il proprio thread. Per una pagina che contiene un blocco Item Details, usa invece il codice [item details](#softr-item-details).