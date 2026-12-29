Der Snippet-Editor öffnet sich. Wählen Sie oberhalb des Inhaltsbereichs `Code View` aus und fügen Sie den folgenden Code in den Inhaltsbereich ein:

[inline-code-attrs-start title = 'DropInBlog FastComments Smart Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

Wenn Sie bei FastComments angemeldet sind, enthält das Snippet Ihre Tenant-ID anstelle von `demo`. Wenn weiterhin `tenantId: 'demo'` angezeigt wird, melden Sie sich an und laden Sie diese Seite neu, oder ersetzen Sie `demo` durch Ihre Tenant-ID.

Geben Sie unter `Snippet Name` auf der rechten Seite einen Namen wie `FastComments` ein. Der Name wird nur innerhalb von DropInBlog angezeigt. Lassen Sie `Active` aktiviert.

<div class="screenshot white-bg">
    <div class="title">FastComments-Code im Snippet-Editor</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="Der in die Code View des DropInBlog Smart Snippet Editors eingefügte FastComments-Code" />
</div>

Beim Speichern des Snippets formatiert der Editor den Code neu und fügt ein `<br>` innerhalb des `<div>` ein. Dies hat keine Auswirkungen auf den Kommentarbereich.