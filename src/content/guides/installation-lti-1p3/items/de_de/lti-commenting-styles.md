Immer wenn ein Dozent FastComments über den LMS-Editor oder die Inhaltsauswahl (eine LTI Deep Linking Platzierung) hinzufügt, fragt FastComments, welcher Kommentierungsstil verwendet werden soll. Dies sind dieselben drei Stile wie in unseren Moodle-, Open LMS-, Chamilo- und Open edX-Plugins.

<div class="screenshot white-bg">
    <div class="title">Der Auswahl dialog für den Kommentierungsstil</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Der FastComments Auswahl dialog für den Kommentierungsstil mit den Optionen Comments, Collab Chat und Collab Chat + Comments" />
</div>

#### Comments

Eine threaded Diskussion. Nutzer posten Kommentare, antworten, stimmen ab und verwenden Mentions. **Comments** ist standardmäßig ausgewählt und fügt denselben Kommentar-Thread hinzu wie frühere Versionen der Integration.

Starts, die nicht über den Auswahl dialog laufen, wie z. B. eine FastComments-Aktivität, die über Moodles Aktivitätsauswahl hinzugefügt wurde, verwenden immer diesen Stil.

#### Collab Chat

Für soziale Annotation einer Lektüre. Der Dozent gibt der Lektüre einen Titel und fügt ihren Text ein. Überschriften, Listen, Links, Tabellen und Formatierungen bleiben erhalten, und Bilder bleiben erhalten, wenn sie über `https` geladen werden.

Studierende öffnen die Lektüre im LMS, markieren eine beliebige Textstelle und diskutieren diese Stelle in einem Chat, der direkt daneben geöffnet wird. Alle Teilnehmer des Kurses sehen die markierten Stellen und können sich an jeder Diskussion beteiligen. Studierende werden über den LTI-Start angemeldet, genau wie bei Kommentaren.

#### Collab Chat + Comments

Dieselbe Lektüre mit Inline-Diskussionen, plus ein threaded Kommentarbereich darunter zur Diskussion der Lektüre als Ganzes.

#### Hinweise zu Lektüren

- **Jede Platzierung hat ihre eigenen Diskussionen.** Eine Lektüre, die in einen anderen Kurs oder in den Kurs des nächsten Semesters kopiert wird, beginnt dort mit frischen Diskussionen. Der Text der Lektüre wird geteilt.
- **Neue Lektüre für Änderungen hinzufügen.** Markierungen sind an den exakten Text der Lektüre gebunden. Sobald Studierende begonnen haben, darüber zu diskutieren, fügen Sie eine neue Lektüre für eine überarbeitete Version hinzu.
- **Eingefügter Inhalt wird bereinigt.** Skripte, Stile, eingebettete Frames und alles andere, was keine einfache Dokumentformatierung ist, werden beim Speichern der Lektüre entfernt. Lektüren können nach der Bereinigung bis zu etwa 500 KB Text umfassen.
- **Bilder werden vom ursprünglichen Host geladen.** Ein in eine Lektüre eingefügtes Bild wird von dem Ort geladen, an dem es gehostet wird, ohne dass die Adresse der LMS-Seite gesendet wird. Der Host sieht jedoch die IP-Adresse des Studierenden.