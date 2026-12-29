Der Smart Snippet funktioniert auf Websites, die DropInBlog mit seinem JS-Embed einbinden, also dem `Blog Script` und `Blog Container` aus `Code & Layout` in DropInBlog. Dies ist die empfohlene Methode, da DropInBlog den Kommentarbereich direkt nach dem Beitragsinhalt platziert.

Eine Website, die das JS-Embed verwendet, kann stattdessen den FastComments-Code auf ihrer eigenen Seite hinzufügen, neben dem DropInBlog-Code. Verwenden Sie dies, wenn der Kommentarbereich außerhalb des Blog-Containers platziert werden soll, zum Beispiel in einem Teil des Seitenlayouts, den DropInBlog nicht rendert. Verwenden Sie nicht beide Methoden, sonst wird der Kommentarbereich doppelt hinzugefügt.

DropInBlog zeigt die Beitragsliste und jeden Beitrag auf derselben Seite an und öffnet einen Beitrag, indem es `?p=` und den Slug des Beitrags an die Adresse anhängt. Der folgende Code lädt den Kommentarbereich nur, wenn die Adresse `?p=` enthält, sodass die Beitragsliste und die Kategorieseiten keinen anzeigen. Wenn das Blog DropInBlogs SEO Supercharger für saubere Beitrags-URLs verwendet, enthalten die Adressen kein `?p=`, verwenden Sie daher stattdessen den Smart Snippet.

Fügen Sie den Code in das HTML der Blog-Seite ein, direkt nach dem `Blog Container`:

[inline-code-attrs-start title = 'DropInBlog JS Embed Mit FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

Die erste Zeile ist der `Blog Container`, der sich bereits auf der Seite befindet. Lassen Sie das `Blog Script` von DropInBlog dort, wo es ist.

Bei dieser Methode erscheint der Kommentarbereich unter allem, was DropInBlog für den Beitrag rendert, einschließlich des `Back to Blog`-Links und der verwandten Beiträge. Um ihn direkt nach dem Beitragsinhalt anzuzeigen, verwenden Sie den Smart Snippet.