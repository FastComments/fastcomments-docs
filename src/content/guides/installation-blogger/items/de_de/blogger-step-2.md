Suchen Sie im Theme-Code das Tag `<data:post.body/>`. Blogger ersetzt dieses Tag durch den Inhalt jedes Beitrags. Fügen Sie den folgenden Code direkt danach ein:

[inline-code-attrs-start title = 'Blogger FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

Wenn Sie bei FastComments angemeldet sind, enthält der Snippet Ihre Tenant-ID anstelle von `demo`. Wenn dort weiterhin `tenantId: 'demo'` steht, melden Sie sich an und laden Sie diese Seite neu, oder ersetzen Sie `demo` durch Ihre Tenant-ID.

Klicken Sie auf `Save`, um das Theme zu speichern.

Der Code funktioniert wie folgt:

- `<b:if cond='data:blog.pageType == "item"'>` beschränkt das Widget auf einzelne Beitragsseiten. Blogger meldet für Beitragsseiten den Seitentyp `item`, für die Startseite `index` und für Archivseiten `archive`, sodass das Widget nicht auf Seiten gerendert wird, die mehrere Beiträge auflisten.
- Die `expr:`-Attribute schreiben die Beitrags-ID, den Permalink und den Titel in das Container-Element. `data:post.id` ist die numerische Beitrags-ID und wird als `urlId` verwendet, damit der Kommentar-Thread am Beitrag hängen bleibt, wenn sich sein Permalink ändert. `data:post.url` wird als Link zum Beitrag in Benachrichtigungen und Moderationstools gespeichert.
- Blogger-Themes sind XML-Dokumente. Die Zeilen `//<![CDATA[` und `//]]>` markieren das Skript als Zeichendaten, damit der Theme-Parser es nicht als Markup zu lesen versucht.

Wenn das Theme `<data:post.body/>` mehr als einmal enthält, fügen Sie den Code nur nach einem davon hinzu. Das Widget rendert in das erste Element mit der ID `fastcomments-widget` auf der Seite.

Öffnen Sie einen beliebigen veröffentlichten Beitrag, um zu bestätigen, dass das Kommentar-Widget unter dem Beitragsinhalt erscheint.