[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Diese API wird verwendet, um Kommentare abzurufen, die einem Benutzer angezeigt werden sollen. Beispielsweise filtert sie automatisch
nicht freigegebene oder Spam-Kommentare heraus.

Die Kosten basieren auf der Anzahl der zurückgegebenen Kommentare, mit `1 Credit pro 30` zurückgegebenen Kommentaren, mindestens jedoch `1`.
Anfragen ohne `urlId`, `userId` oder `hashTag` durchsuchen Ihren gesamten Tenant und kosten das `10-fache`. Zum Beispiel kostet das Abrufen von 150 Kommentaren
`5` Credits mit einer `urlId` und `50` Credits nur mit einem `fromDate`.

### Paginierung

Die Paginierung kann auf zwei Arten erfolgen, abhängig von den Leistungsanforderungen und dem Anwendungsfall:

1. Am schnellsten: **Vorberechnete Paginierung**:
   1. So funktioniert FastComments, wenn Sie unsere vorgefertigten Widgets und Clients verwenden.
   2. Das Klicken auf „Weiter“ erhöht einfach die Seitenzahl.
   3. Sie können sich dies so vorstellen, als würde es aus einem Key-Value-Store abgerufen.
   4. Definieren Sie auf diese Weise einfach einen `page`-Parameter beginnend bei `0` und eine Sortierrichtung als `direction`.
   5. Seitengrößen können über Anpassungsregeln angepasst werden.
2. Am flexibelsten: **Flexible Paginierung**:
   1. Auf diese Weise können Sie benutzerdefinierte `limit`- und `skip`-Parameter definieren. Übergeben Sie kein `page`.
   2. Die Sortierrichtung `direction` wird ebenfalls unterstützt.
   3. `limit` ist die Gesamtzahl der zurückzugebenden Elemente, nachdem `skip` angewendet wurde.
      - Beispiel: Setzen Sie `skip = 200, limit = 100`, wenn `page size = 100` und `page = 2`.
   4. Untergeordnete Kommentare zählen weiterhin zur Paginierung. Dies können Sie mit der Option `asTree` umgehen.
      - Sie können untergeordnete Kommentare über `limitChildren` und `skipChildren` paginieren.
      - Sie können die Tiefe der zurückgegebenen Threads über `maxTreeDepth` begrenzen.

### Threads

1. Bei Verwendung von `Vorberechneter Paginierung` werden Kommentare nach *Seite* gruppiert, und Kommentare in Threads wirken sich auf die gesamte Seite aus.
   1. Auf diese Weise können Threads auf dem Client anhand von `parentId` bestimmt werden.
   2. Zum Beispiel erhalten Sie bei einer Seite mit einem Kommentar auf oberster Ebene und 29 Antworten und dem Setzen von `page=0` in der API nur den Kommentar auf oberster Ebene und die 29 untergeordneten Kommentare.
2. Bei Verwendung von `Flexibler Paginierung` können Sie einen `parentId`-Parameter definieren.
   1. Setzen Sie diesen auf null, um nur Kommentare auf oberster Ebene zu erhalten.
   2. Um dann Threads anzuzeigen, rufen Sie die API erneut auf und übergeben Sie `parentId`.
   3. Eine gängige Lösung ist ein API-Aufruf für die Kommentare auf oberster Ebene, gefolgt von parallelen API-Aufrufen, um die Kommentare für die untergeordneten Elemente jedes Kommentars zu erhalten.
3. __NEU ab Februar 2023!__ Abrufen als Baum mit `&asTree=true`.
   1. Sie können sich dies als `Flexible Paginierung als Baum` vorstellen.
   2. Nur die Kommentare auf oberster Ebene zählen zur Paginierung.
   3. Setzen Sie `parentId=null`, um den Baum an der Wurzel zu starten (Sie müssen `parentId` setzen).
   4. Setzen Sie `skip` und `limit` für die Paginierung.
   5. Setzen Sie `asTree` auf `true`.
   6. Die Credit-Kosten steigen um das `2-fache`, da unser Backend in diesem Szenario deutlich mehr Arbeit leisten muss.
   7. Setzen Sie `maxTreeDepth`, `limitChildren` und `skipChildren` nach Bedarf.

### Bäume erklärt

Bei Verwendung von `asTree` kann die Paginierung schwer nachvollziehbar sein. Hier ist eine hilfreiche Grafik:

<div class="screenshot white-bg">
    <div class="title">Baum-Paginierungs-Diagramm</div>
    <img class="screenshot-image" src="/images/fastcomments-comments-api-tree.png" alt="Baum-Paginierungs-Diagramm" />
</div>

### Abrufen von Kommentaren im Kontext eines Benutzers

Die `/comments`-API kann in zwei Kontexten für unterschiedliche Anwendungsfälle verwendet werden:

- Zum Zurückgeben von Kommentaren, sortiert und mit Informationen versehen, um Ihren eigenen Client zu erstellen.
  - Definieren Sie in diesem Fall einen `contextUserId`-Abfrageparameter.
- Zum Abrufen von Kommentaren aus Ihrem Backend für benutzerdefinierte Integrationen.
  - Die Plattform greift ohne `contextUserId` standardmäßig darauf zurück.

[inline-code-attrs-start title = 'Kommentare Vorberechnete Paginierung'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&page=0&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR'
[inline-code-end]

[inline-code-attrs-start title = 'Kommentare Flexible Paginierung'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10'
[inline-code-end]

[inline-code-attrs-start title = 'Kommentare Flexible Paginierung im Benutzerkontext'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Kommentare Flexible Paginierung im Benutzerkontext, nur Kommentare auf oberster Ebene'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null'
[inline-code-end]

### Kommentare als Baum abrufen

Es ist möglich, die Kommentare als Baum zurückzugeben, wobei bei der Paginierung nur die Kommentare auf oberster Ebene gezählt werden.

[inline-code-attrs-start title = 'Kommentare als Baum im Benutzerkontext'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true'
[inline-code-end]

Möchten Sie nur die Kommentare auf oberster Ebene und die unmittelbaren untergeordneten Kommentare erhalten? Hier ist eine Möglichkeit:

[inline-code-attrs-start title = 'Kommentare als Baum mit maximaler Tiefe'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&maxTreeDepth=1&limitChildren=10'
[inline-code-end]

In Ihrer Benutzeroberfläche müssen Sie jedoch möglicherweise wissen, ob ein „Antworten anzeigen“-Button bei jedem Kommentar angezeigt werden soll. Beim Abrufen von Kommentaren als Baum gibt es eine `hasChildren`-Eigenschaft, die bei Bedarf an Kommentare angehängt wird.

### Kommentare als Baum abrufen, Suche nach Hash-Tag

Es ist möglich, über die API nach Hashtags zu suchen, über Ihren gesamten Tenant hinweg (nicht auf eine Seite oder `urlId` beschränkt).

In diesem Beispiel lassen wir `urlId` weg und suchen nach mehreren Hashtags. Die API gibt nur Kommentare zurück, die alle angeforderten Hashtags enthalten.

[inline-code-attrs-start title = 'Kommentare als Baum im Benutzerkontext, nach Hash-Tag'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&hashTag=TestTag&hashTag=OtherTestTag'
[inline-code-end]

### Alle Anfrageparameter

[inline-code-attrs-start title = 'Kommentare Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Die urlId (Seiten-URL oder Artikel-ID), mit der die Kommentare verknüpft sind. **/
    urlId?: string
    /** Begrenzt die zurückgegebenen Kommentare auf diesen Benutzer. **/
    userId?: string
    /** Verwenden Sie dies, um nach Hashtag zu suchen. Um auf die Schnittmenge mehrerer Hashtags einzugrenzen, verwenden Sie &hashTag=a&hashTag=b. **/
    hashTag?: string
    /** Gibt nur Kommentare mit einem Datum an oder nach diesem Zeitpunkt zurück, in Millisekunden seit der Epoche. Ohne urlId, userId oder hashTag betragen die Credit-Kosten das 10-fache. **/
    fromDate?: number
    /** Gibt nur Kommentare mit einem Datum an oder vor diesem Zeitpunkt zurück, in Millisekunden seit der Epoche. Ohne urlId, userId oder hashTag betragen die Credit-Kosten das 10-fache. **/
    toDate?: number
    /** Die Sortierrichtung. Standard ist MR (Most Relevant). Weitere Optionen sind OF (Oldest First) und NF (Newest First). **/
    direction?: 'MR' | 'OF' | 'NF'
    /** Vorberechnete Paginierung: Die abzurufende Seite, beginnend mit 0. Übergeben Sie -1 für alle Kommentare (bis zu 250). **/
    page?: number
    /** Flexible Paginierung: Wie viele Kommentare sollen wir zurückgeben? **/
    limit?: number
    /** Flexible Paginierung: Wie viele untergeordnete Kommentare sollen wir für jedes übergeordnete Element zurückgeben? **/
    limitChildren?: number
    /** Flexible Paginierung: Wie viele Kommentare sollen wir überspringen? **/
    skip?: number
    /** Flexible Paginierung: Wie viele untergeordnete Kommentare sollen wir für jedes übergeordnete Element überspringen? **/
    skipChildren?: number
    /** Zum Bestimmen von blockierten und gemeldeten Kommentaren. **/
    contextUserId?: string
    /** Zum Bestimmen von blockierten und gemeldeten Kommentaren. **/
    anonUserId?: string
    /** Zum Abrufen untergeordneter Kommentare. **/
    parentId?: string
    /** Zum Abrufen als Baum. **/
    asTree?: boolean
    /** Wie tief in den Baum sollen wir Daten zurückgeben? 0 gibt keine untergeordneten Elemente zurück. 1 gibt unmittelbare untergeordnete Elemente zurück, usw. **/
    maxTreeDepth?: number
}
[inline-code-end]

### Die Antwort

[inline-code-attrs-start title = 'Kommentare Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsResponse {
    status: 'success' | 'failed'
    /** Bei Fehlschlag enthalten. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'missing-date' | 'unauthorized-page' | 'invalid-pagination-request' | 'invalid-limit' | 'invalid-limit-children' | 'invalid-skip' | 'invalid-skip-children' | 'invalid-max-tree-depth'
    /** Bei Fehlschlag enthalten. **/
    reason?: string
    /** Die Kommentare! **/
    comments: Comment[]
}
[inline-code-end]

### Hilfreiche Tipps

#### URL ID

Sie möchten die `Comment`-API wahrscheinlich mit dem `urlId`-Parameter verwenden. Sie können zuerst die `Pages`-API aufrufen, um zu sehen, wie die für Sie verfügbaren `urlId`-Werte aussehen.

#### Anonyme Aktionen

Für anonymes Kommentieren sollten Sie beim Abrufen von Kommentaren sowie beim Melden und Blockieren `anonUserId` übergeben.

(!) Dies ist für viele App-Stores erforderlich, da Benutzer in der Lage sein müssen, benutzererstellte Inhalte, die sie sehen können, zu melden, auch wenn sie nicht angemeldet sind. Andernfalls könnte Ihre App aus dem jeweiligen Store entfernt werden.

#### Kommentare werden nicht zurückgegeben

Überprüfen Sie, ob Ihre Kommentare freigegeben sind und kein Spam sind.