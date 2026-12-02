In Strapi 5, un documento raggruppa le versioni bozza e pubblicate di una voce per ogni locale, e la REST API identifica un documento tramite il suo `documentId`. Usare il `documentId` come ID del thread di FastComments mantiene i commenti collegati alla voce quando slug, titolo o URL cambiano.

Il frontend di solito carica una voce tramite il suo slug. Gli esempi in questa guida usano un collection type con API ID plurale `articles` e un campo `slug`. Sostituiscili con i nomi del tuo content type e campo.

[inline-code-attrs-start title = 'Trovare una voce per slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

La risposta contiene le voci corrispondenti nell'array `data`. Ogni voce include il suo `documentId`:

[inline-code-attrs-start title = 'Risposta'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

Usa `data[0].documentId` come ID del thread. Non usare l'`id` numerico: in Strapi 5 differisce tra le localizzazioni dello stesso documento.

#### Accesso alla REST API

I content type sono privati per impostazione predefinita. Per consentire al frontend di leggere le voci, esegui una delle seguenti operazioni:

- Nel pannello di amministrazione, apri Users & Permissions plugin > Roles, modifica il ruolo Public, abilita l'azione `find` per il content type e clicca su Save.
- Crea un token Read-only in Settings > Global settings > API Tokens e invialo nell'header `Authorization: Bearer <token>`. Invia il token solo da codice lato server, in modo che non sia esposto ai browser.

#### Contenuto pubblicato e localizzazioni

La REST API restituisce la versione pubblicata dei documenti a meno che la richiesta non imposti `status=draft`. Il `documentId` è lo stesso per la versione bozza e quella pubblicata.

Tutte le localizzazioni di un documento condividono lo stesso `documentId`, quindi ogni localizzazione di una voce mostra lo stesso thread di commenti. Per mantenere un thread separato per ogni localizzazione, combina i due valori, ad esempio `documentId + '-' + locale`.

#### Strapi 4

In Strapi 4, la risposta della REST API non include `documentId`. Ogni voce ha un `id` numerico e i suoi campi sono annidati sotto `attributes`. Usa `data[0].id` come ID del thread e leggi i campi da `data[0].attributes`.