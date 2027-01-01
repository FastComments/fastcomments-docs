Jede Seite hat ihren eigenen Kommentar-Thread. Standardmäßig identifiziert das Widget den Thread über die Seiten-URL, sodass derselbe Code in mehr als eine benutzerdefinierte Seite eingefügt werden kann.

Wenn sich der Slug der Seite ändert oder eine benutzerdefinierte Domain mit der Website verbunden wird, ändert sich die Seiten-URL. Die Seite zeigt dann einen neuen, leeren Thread an. Um denselben Thread beizubehalten, wenn sich die URL ändert, setzen Sie `urlId` auf einen festen Wert:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'FastComments Podpage Code mit einer festen Thread-ID'; code-example-end]

Verwenden Sie auf jeder Seite einen anderen `urlId`-Wert. Seiten mit demselben Wert zeigen dieselben Kommentare an. Legen Sie den Wert fest, bevor die Seite Kommentare erhält, da Kommentare, die unter der Seiten-URL hinterlassen wurden, nicht unter einer neuen `urlId` erscheinen.

Weitere Informationen finden Sie in der [urlId-Dokumentation](/guide-customizations-and-configuration.html#url-id).