Jedes Mal, wenn ein Dozent FastComments zu einer Seite, einem Quiz, einer Ankündigung oder einem Modul hinzufügt, fragt FastComments, welcher Kommentarstil verwendet werden soll. Dies sind dieselben drei Stile wie in unseren Moodle-, Open LMS-, Chamilo- und Open edX-Plugins.

<div class="screenshot white-bg">
    <div class="title">Auswahl eines Kommentarstils in Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Der FastComments Kommentarstil-Auswahldialog innerhalb des Canvas Link Resource from External Tool Dialogs" />
</div>

#### Comments

Eine threaded Diskussion. Nutzer posten Kommentare, antworten, stimmen ab und verwenden Mentions. **Comments** ist standardmäßig ausgewählt und fügt denselben Kommentarthread hinzu wie frühere Versionen der Integration, sodass Dozenten, die nur Kommentare möchten, einfach auf **Add** klicken und fertig sind.

Kommentare unter Aufgaben (die Platzierung **Assignment View**) verwenden immer diesen Stil. Dort wird nichts abgefragt.

#### Collab Chat

Für soziale Annotation einer Lektüre. Der Dozent gibt der Lektüre einen Titel und fügt ihren Text ein (aus einem Dokument, einer Webseite oder sonstwoher). Überschriften, Listen, Links, Tabellen und Formatierungen bleiben erhalten. Bilder bleiben erhalten, wenn sie über `https` geladen werden.

Studierende öffnen die Lektüre in Canvas, markieren eine beliebige Textstelle und diskutieren diese Stelle in einem Chat, der direkt daneben geöffnet wird. Alle Teilnehmer des Kurses sehen die markierten Stellen und können sich an jeder Diskussion beteiligen. Eine Leiste über der Lektüre zeigt, wie viele Diskussionen es gibt und wer online ist.

<div class="screenshot white-bg">
    <div class="title">Eine Collab-Chat-Lektüre in einem Canvas-Modul</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-reading.png" alt="Eine Lektüre in Canvas mit einer markierten Textstelle und der Collab-Chat-Leiste, die eine Diskussion anzeigt" />
</div>

#### Collab Chat + Comments

Dieselbe Lektüre mit Inline-Diskussionen, plus ein threaded Kommentarbereich darunter zur Diskussion der Lektüre als Ganzes.

#### Hinweise zu Lektüren

- **Jede Platzierung hat ihre eigenen Diskussionen.** Eine Lektüre, die zu zwei Kursen hinzugefügt oder in den Kurs des nächsten Semesters kopiert wird, beginnt in jedem mit frischen Diskussionen. Der Text der Lektüre wird geteilt.
- **Neue Lektüre für Änderungen hinzufügen.** Markierungen sind an den genauen Text der Lektüre gebunden. Sobald Studierende begonnen haben, darüber zu diskutieren, fügen Sie für eine überarbeitete Version eine neue Lektüre hinzu, statt zu erwarten, dass die alten Diskussionen übernommen werden.
- **Eingefügte Inhalte werden bereinigt.** Skripte, Styles, eingebettete Frames und alles andere, was keine einfache Dokumentformatierung ist, werden beim Speichern der Lektüre entfernt. Lektüren können nach der Bereinigung bis zu etwa 500 KB Text umfassen.
- **Bilder werden von ihrem ursprünglichen Host geladen.** Ein in eine Lektüre eingefügtes Bild wird von dem Ort geladen, an dem es gehostet wird, ohne dass die Canvas-Seitenadresse übermittelt wird, aber dieser Host sieht die IP-Adresse des Studierenden. Verwenden Sie Bilder von Hosts, denen Ihre Einrichtung vertraut.