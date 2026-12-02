Fügen Sie den folgenden Code in das Einbettungscode-Feld ein und klicken Sie dann auf **Weiter** und **Einfügen**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Google Sites FastComments Code'; code-example-end]

Ändern Sie die beiden hervorgehobenen Werte für jede Seite:

- `urlId` identifiziert den Kommentar-Thread. Verwenden Sie auf jeder Seite einen anderen Wert, zum Beispiel `'about-page'` oder `'contact-page'`. Seiten, die dieselbe `urlId` verwenden, zeigen denselben Thread.
- `url` ist die veröffentlichte Adresse der Seite. Sie wird für Links zur Seite verwendet, zum Beispiel in Benachrichtigungs-E-Mails.

Google Sites führt Einbettungscode in einem separaten Frame aus, der von einer Google-Domain bereitgestellt wird, nicht unter der Seitenadresse Ihrer Website. Ohne `urlId` verwendet das Widget die Adresse dieses Frames, die sich zwischen Seitenaufrufen ändert, sodass der Thread nicht wieder gefunden werden würde. Setzen Sie `urlId` in jeder Einbettung.