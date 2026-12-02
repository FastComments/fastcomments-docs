La Global CDN di Pantheon mette in cache le pagine complete. FastComments funziona con essa senza regole di cache o esclusioni, sia su WordPress che su Drupal.

#### Visitatori anonimi

Il plugin WordPress e il modulo Drupal producono un elemento contenitore e uno script che viene caricato da `cdn.fastcomments.com` e chiama `FastCommentsUI`. I commenti vengono caricati nel browser del visitatore, non renderizzati nell'HTML. La configurazione del widget nella pagina è la stessa per ogni visitatore anonimo di una pagina, quindi le pagine in cache sono corrette per tutti i visitatori anonimi, e i nuovi commenti appaiono senza dover svuotare la cache.

Il modulo Drupal aggiunge inoltre il contesto di cache `user` e il tag di cache `config:fastcomments.settings` al proprio output, così la render cache di Drupal stessa varia il widget per utente e lo invalida quando le impostazioni del modulo vengono salvate.

#### Utenti autenticati e SSO

Con SSO abilitato, l'HTML della pagina contiene il payload SSO dell'utente autenticato. La Global CDN non mette in cache le richieste che contengono un cookie di sessione. L'elenco dei pattern di cookie che invalidano la cache di Pantheon include ([Documentazione Pantheon: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, che corrisponde ai cookie di sessione `SESS` e `SSESS` di Drupal.
- `wordpress[A-Za-z0-9_]*`, che corrisponde al cookie `wordpress_logged_in_` di WordPress.

Le richieste degli utenti autenticati bypassano la cache, quindi un payload SSO non viene mai memorizzato in una pagina in cache né servito a un altro visitatore. L'elenco dei cookie è impostato da Pantheon per l'intera piattaforma e non può essere modificato per singolo sito.

#### Svuotare la cache

Svuota la cache di un ambiente dopo aver abilitato, configurato o rimosso FastComments su di esso:

- Nella Site Dashboard, apri l'ambiente e clicca su `Clear Caches`. Questo svuota le cache dell'ambiente e la Global CDN.
- Con Terminus:

[inline-code-attrs-start title = 'Svuotare la cache dell\'ambiente Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Quando si effettua il deploy su Live dalla dashboard, l'opzione `Clear Caches` svuota la cache come parte del deploy. Le personalizzazioni del widget effettuate nella dashboard di FastComments non richiedono lo svuotamento della cache, perché il widget le carica nel browser.