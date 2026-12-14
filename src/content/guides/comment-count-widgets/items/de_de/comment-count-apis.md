Es gibt einige Endpunkte, um die Zählungen abzurufen, je nachdem, was Sie benötigen und ob Sie sie aus einem Browser, einem Server oder über das
API SDK abrufen möchten.

## Öffentliche Kommentarzählungen

Sie können die öffentlichen Kommentarzählungen über die oben genannten Widgets oder über die APIs, die diese verwenden, abrufen. Diese APIs sind seit 2019 unverändert und
werden sich nie ändern.

[inline-code-attrs-start title = 'Endpunkt für einzelne Zählung'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Dies gibt eine Struktur wie folgt zurück:

[inline-code-attrs-start title = 'Antwort des Endpunkts für einzelne Zählung'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

Die Eigenschaft `postfix` ist immer enthalten.

[inline-code-attrs-start title = 'Endpunkt für Sammelzählung'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Dies gibt eine Struktur wie folgt zurück:

[inline-code-attrs-start title = 'Antwort des Endpunkts für Sammelzählung'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

Das Objekt `counts` wird nur für Seiten gefüllt, die Zählungen haben. Behandeln Sie daher eine in `counts` fehlende `urlId` als null Kommentare. Jeder Schlüssel in `counts` ist die `urlId` genau so, wie Sie sie gesendet haben. Die Map `translations` ist immer vorhanden, da sie für das Widget verwendet wird.

Sie können bis zu 2.000 `urlIds` pro Anfrage anfordern. Anfragen mit mehr geben einen `422` mit dem Code `too-many-ids` zurück. Um Zählungen für weitere Seiten zu erhalten, verteilen Sie diese auf mehrere Aufrufe.

Der Sammelendpunkt ist die beste Möglichkeit, Zählungen für eine Liste von Seiten anzuzeigen, z. B. einen Artikelindex oder eine Kategorieseite. Ein einziger Aufruf deckt die gesamte Liste ab, aus dem Browser oder von Ihrem Server. Es wird kein API-Schlüssel benötigt.

### Credits

Jeder Aufruf der öffentlichen Zähl-Endpunkte verbraucht ein Small Widget Credit und keine API-Credits. Ein Sammelaufruf verbraucht ein Credit, unabhängig davon, wie viele `urlIds` er enthält. Das Abrufen der Zählungen für eine Liste von 50 Artikeln in einem einzigen Sammelaufruf kostet also 1 Credit statt 50.

### Verhalten öffentlicher Endpunkte / Caching

Die öffentlichen Endpunkte verfügen über einen 60-Sekunden-Caching-Mechanismus, um Verkehrsspitzen zu bewältigen. Intern handelt es sich um einen pro-Thread-LRU-Cache im Speicher auf dem Server,
sodass Sie sehen können, dass sich die Zählungen leicht ändern (vorübergehend ansteigen und dann wieder sinken), wenn viele Kommentare hinterlassen werden.

Die öffentlichen Endpunkte geben immer die *Gesamtanzahl* der Kommentare zurück, nicht die Anzahl der Root-Kommentare.

### Serverseitige APIs / SDK

Um Kommentare von Ihrem Server abzurufen, rufen Sie die [Pages API](/guide-api.html#page-structure) auf und holen Sie das Seitenobjekt, das die Gesamtanzahl der Kommentare
und die Anzahl der Root-Kommentare enthält. Wir bieten SDKs an, mit denen Sie diese API aufrufen können, ohne die API-Anfrage manuell zu erstellen, und die typisierte Rückgabewerte liefern.

`GET /api/v1/pages/by-url-id` gibt eine einzelne Seite zurück. `GET /api/v1/pages` gibt jede Seite Ihres Kontos in einer einzigen Antwort ohne Paginierung zurück. Auf einer Website mit
vielen Seiten ist dies daher für gelegentliche vollständige Synchronisierungen gedacht, nicht für die Darstellung von Zählungen. Um Zählungen für viele Seiten gleichzeitig anzuzeigen, verwenden Sie den oben genannten Sammelendpunkt.