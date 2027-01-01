Il codice imposta `urlId`, che identifica il thread dei commenti, al percorso dell'articolo. Ad esempio, l'articolo all'indirizzo `https://docs.example.com/docs/set-up-billing` ha come `urlId` `/docs/set-up-billing`. I parametri di query, l'hash dell'URL e il dominio non fanno parte del valore.

- La modifica dello slug di un articolo ne cambia il percorso, e l'articolo mostra quindi un thread nuovo e vuoto. Una regola di reindirizzamento in Document360 non sposta i commenti. Modificare solo il titolo non cambia lo slug.
- Un articolo nella lingua predefinita può essere disponibile sia con che senza il codice lingua nell'URL, ad esempio `/docs/en/set-up-billing` e `/docs/set-up-billing`. Il codice rimuove il codice lingua predefinita dal percorso in modo che entrambi gli URL mostrino lo stesso thread.
- Le traduzioni in altre lingue mantengono il proprio codice lingua nel percorso, quindi ogni traduzione ha il proprio thread.

Modificare `DEFAULT_LANGUAGE` dopo che sono stati lasciati dei commenti cambia il `urlId` di alcuni articoli, che mostreranno quindi un thread diverso.

Per ulteriori informazioni, consulta la [documentazione su urlId](/guide-customizations-and-configuration.html#url-id).