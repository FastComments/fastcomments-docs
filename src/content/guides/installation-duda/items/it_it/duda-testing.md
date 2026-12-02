Le linee guida di Duda per il codice personalizzato raccomandano di creare un backup del sito prima di aggiungere codice personalizzato e di testare il codice su una pagina di test separata.

L'anteprima di Duda viene eseguita su HTTPS. Il codice di FastComments carica il suo script su HTTPS, quindi è compatibile con l'anteprima e l'editor.

Per visualizzare in anteprima una pagina al di fuori dell'iframe dell'editor, modificare il link dell'editor nella seguente forma, dove `xxxxx` è l'identificatore del sito dal link del proprio editor:

[inline-code-attrs-start title = 'URL di anteprima Duda'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

I thread dei commenti sono identificati dall'URL della pagina. Un thread creato da un URL di anteprima è separato dal thread sulla pagina pubblicata, quindi verificare il risultato finale sul sito pubblicato.

Il supporto di Duda non fornisce assistenza per il codice personalizzato. Per problemi con il widget dei commenti, contattare il supporto di FastComments.