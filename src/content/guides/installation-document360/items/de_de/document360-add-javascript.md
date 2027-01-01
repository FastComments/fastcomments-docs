1. Gehen Sie im Knowledge-Base-Portal zu `Settings` > `Knowledge base site`.
2. Öffnen Sie im linken Navigationsbereich `Site customization` und klicken Sie auf `Custom CSS & JavaScript`.
3. Wählen Sie den Tab `JavaScript` aus.
4. Fügen Sie den folgenden Code ein. Falls der Editor bereits Code enthält, fügen Sie ihn nach dem vorhandenen Code ein.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Der Sprachcode der Standardsprache Ihrer Knowledge Base.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Geben Sie false zurück, um Kommentare in einem Artikel auszublenden.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Nur Artikelseiten enthalten ein d360-article-content-Element.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. Ersetzen Sie `demo` durch Ihre Tenant-ID, die im [Code-Snippet in Ihrem FastComments-Konto](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.
6. Wenn die Standardsprache Ihrer Knowledge Base nicht Englisch ist, ersetzen Sie `en` durch den entsprechenden Sprachcode.
7. Klicken Sie auf `Save`.

Der Tab `JavaScript` akzeptiert nur JavaScript. Fügen Sie keine `<script>`-Tags um den Code hinzu.

Wenn sich Ihr FastComments-Konto in der EU-Region befindet, laden Sie das Skript von `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` und fügen Sie `region: 'eu'` zu dem Objekt hinzu, das an `window.FastCommentsUI` übergeben wird.

Der Code verhält sich wie folgt:

- Das FastComments-Skript wird einmal geladen. Document360 löst das `articleload`-Ereignis jedes Mal aus, wenn Artikelinhalte aktualisiert werden, und `render` wird bei jedem Ereignis ausgeführt.
- Wenn der Leser einen anderen Artikel öffnet, wird das vorherige Widget mit `destroy()` entfernt und ein neues Widget für den neuen Artikel erstellt.
- Das Widget wird am Ende des Hauptinhaltsbereichs platziert, unterhalb des Artikels, der Feedback-Aufforderung und den verwandten Artikeln.
- Die Startseite enthält keinen Artikel, daher erscheint das Widget dort nicht.

Die Element-ID `main-content` und der Elementname `d360-article-content` stammen aus dem Markup von Document360-Sites und sind in der Dokumentation von Document360 nicht beschrieben. Wenn das Widget nach einem Document360-Update nicht mehr angezeigt wird, prüfen Sie, ob beide auf einer Artikelseite noch vorhanden sind.