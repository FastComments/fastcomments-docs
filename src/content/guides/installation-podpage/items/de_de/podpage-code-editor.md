Podpages visueller Editor kann handgeschriebenes HTML beim Speichern einer Seite umschreiben. Podpage beschreibt die `<>`-Quellansicht als geeignet für Einbettungen und kleine Snippets und stellt einen Code-Editor für Seiten bereit, auf denen das HTML genau so bleiben muss, wie es geschrieben wurde.

Wenn das Widget nach dem Bearbeiten der Seite nicht mehr angezeigt wird, hat der visuelle Editor möglicherweise den FastComments-Code geändert. Um dies zu verhindern, wechseln Sie die Seite zum Code-Editor:

1. Gehen Sie im Podpage-Dashboard zu `Pages`, öffnen Sie die benutzerdefinierte Seite und klicken Sie auf `Edit Page`.
2. Klicken Sie oben im Editor auf `Switch to the code editor`. Podpage speichert die Seite und öffnet sie im Code-Editor erneut.
3. Prüfen Sie, ob der FastComments-Code vollständig ist, und fügen Sie ihn andernfalls erneut ein.
4. Klicken Sie auf `Save`.

Ein Zurückwechseln zum visuellen Editor kann dazu führen, dass dieser beim ersten Speichern der Seite Teile des HTML der Seite umschreibt oder entfernt.

#### Canvas-Seiten

Eine benutzerdefinierte Seite, deren `Page Style` auf `Canvas` gesetzt ist, hat keine Inhaltsspalte, sodass das Widget die volle Breite der Seite einnimmt. Podpage-Seiten laden Bootstrap 4, sodass dem Widget die Standard-Inhaltsbreite gegeben werden kann, indem der FastComments-Code in ein Element mit der Klasse `container` platziert wird:

[inline-code-attrs-start title = 'Container für eine Canvas-Seite'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Fügen Sie hier den FastComments-Code ein -->
</div>
[inline-code-end]