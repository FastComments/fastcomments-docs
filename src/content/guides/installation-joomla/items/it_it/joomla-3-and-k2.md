I siti che utilizzano ancora Joomla 3.9 o 3.10 usano un pacchetto separato, FastComments for Joomla 3. Ha le stesse funzionalità, impostazioni e identificatori di thread del pacchetto per Joomla 4.4 e successivi, e sostituisce anche i commenti nativi di K2 sugli elementi K2.

Richiede Joomla 3.9 o 3.10 e PHP 5.6 o successivo. K2 è opzionale.

## Installare il pacchetto per Joomla 3

1. Scaricare `pkg_fastcomments-joomla3-<version>.zip` dall'[ultima release per Joomla 3](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. Nell'amministrazione di Joomla, andare su `Extensions > Manage > Install` e caricare il file ZIP.
3. Seguire il link nel messaggio di conferma per accedere alle impostazioni di **Content - FastComments**, inserire il proprio Tenant ID e salvare.

Il pacchetto installa il plugin **Content - FastComments**, un plugin **K2 - FastComments** e gli stessi quattro moduli. Entrambi i plugin sono abilitati all'installazione. Le nuove versioni compaiono in `Extensions > Manage > Update`.

## Elementi K2

Con K2 installato, FastComments viene mostrato al posto dei commenti nativi di K2 su ogni elemento K2, e i conteggi dei commenti compaiono negli elenchi K2. Il plugin K2 utilizza le impostazioni di **Content - FastComments** e segue le opzioni **Comments** di K2 per ogni categoria ed elemento: un elemento con i commenti disattivati non riceve né widget né conteggio. La sincronizzazione delle pagine e le email degli autori funzionano per gli elementi K2 come per gli articoli.

La scheda **K2** di **Content - FastComments** imposta l'identificatore di thread di ogni elemento. **Item ID**, il valore predefinito, denomina il thread con il semplice ID dell'elemento K2, ad esempio `9263`. I plugin K2 per Disqus e JComments utilizzano lo stesso identificatore. **k2-item-ID** lo denomina invece `k2-item-9263`.

## Spostare i commenti K2 da Disqus

Se i tuoi elementi K2 utilizzavano il plugin Disqus, mantieni **K2 Thread Identifier** su **Item ID**. Quindi importa l'esportazione di Disqus in [Import](https://fastcomments.com/auth/my-account/manage-data/import) nel tuo account FastComments e spunta **Use Disqus Identifiers instead of page URLs**. Ogni elemento K2 mostrerà così i suoi vecchi commenti Disqus.

## Aggiornamento a Joomla 4.4 o successivo

Il pacchetto per Joomla 3 continua a funzionare dopo l'aggiornamento del core del sito a Joomla 4.4, e Joomla offrirà quindi il pacchetto per Joomla 4.4 e successivi in `System > Update > Extensions`. Puoi anche [scaricarlo](https://github.com/FastComments/fastcomments-joomla/releases/latest) e installarlo sopra il pacchetto per Joomla 3. Mantiene le impostazioni dei plugin, e gli articoli conservano i loro identificatori di thread e i commenti.

<sup>Nota!</sup> K2 funziona solo su Joomla 3, quindi gli elementi K2 necessitano di una nuova collocazione, come gli articoli di Joomla, prima dell'aggiornamento. Per mantenere i commenti di un elemento dopo lo spostamento, imposta il **Thread Identifier** del nuovo articolo sull'identificatore precedente dell'elemento.

Il codice sorgente e le release sono disponibili su [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).