Skripte werden geladen, wenn Hexo startet. Falls `hexo server` bereits läuft, stoppen Sie es und starten Sie es erneut, damit `scripts/fastcomments.js` geladen wird:

[inline-code-attrs-start title = 'Lokalen Server starten'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Öffnen Sie einen Beitrag unter `http://localhost:4000/`, um zu prüfen, ob das Kommentar-Widget unter dem Beitragsinhalt erscheint.

Wenn das Widget wie erwartet angezeigt wird, generieren und deployen Sie die Website mit Ihrem üblichen Workflow, zum Beispiel:

[inline-code-attrs-start title = 'Generieren und Deployen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` entfernt die Cache-Datei und die zuvor generierten Dateien, sodass alle Beiträge mit dem neuen Skript neu generiert werden.