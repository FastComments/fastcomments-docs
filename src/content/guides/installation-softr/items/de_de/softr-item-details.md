Diese Schritte gelten für Softr Classic Apps.

Ein Item Details Block zeigt jeden Datensatz auf derselben Seite an. Der Datensatz wird über die URL ausgewählt, zum Beispiel `https://yourapp.softr.app/item-details?recordId=XXXXX`. Ein Custom Code Block auf dieser Seite bedient alle Datensätze, und der Code verwendet die Datensatz-ID, um den Kommentar-Thread zu identifizieren.

1. Öffnen Sie die Seite, die den Item Details Block enthält, in der Softr Studio.
2. Fügen Sie einen Block unterhalb des Item Details Blocks hinzu und wählen Sie `Static`, dann `Custom code`.
3. Öffnen Sie die Blockeinstellungen und fügen Sie den folgenden Code ein:

[inline-code-attrs-start title = 'FastComments Softr Item Details Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URLs enden auf /r/ gefolgt von der Datensatz-ID.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Ohne Datensatz gibt es keinen anzuzeigenden Thread.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

Ersetzen Sie `demo` durch Ihre Tenant-ID, die auf der [Account-Code-Seite](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.

Veröffentlichen Sie die App und öffnen Sie dann zwei Datensätze aus Ihrer Liste. Jeder Datensatz hat seinen eigenen Kommentar-Thread.

#### Datensatz-URLs

Softr dokumentiert zwei URL-Formen für einen Datensatz: den `recordId`-Query-Parameter und die SEO-Form `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Der Code liest die Datensatz-ID aus beiden Formen.

Wenn die URL keine Datensatz-ID enthält, rendert der Code das Widget nicht.

#### Verwendung mehrerer Item Details Seiten

Der Thread wird durch die Datensatz-ID und nicht durch die Seite identifiziert. Wenn zwei Item Details Seiten denselben Datensatz anzeigen, zeigen beide dieselben Kommentare an. Um die Threads getrennt zu halten, ändern Sie das Präfix `softr-record-` auf einer der Seiten. Siehe [URL ID](/guide-customizations-and-configuration.html#url-id) für Details.