Sobald ein Administrator FastComments als LTI 1.3 Advantage Tool registriert und die Richtlinien der Institution genehmigt hat, fügen Dozenten es über die standardmäßigen Blackboard-Platzierungspunkte zu Kursen hinzu. Die genauen Schritte unterscheiden sich zwischen Ultra Course View und Original Course View, daher werden beide im Folgenden behandelt.

#### Ultra Course View

Ultra Course View ist ab 2026 der Standard in Blackboard Learn SaaS.

1. Öffnen Sie den Kurs und gehen Sie zur Seite **Course Content**.
2. Fahren Sie mit der Maus über die Stelle oder tippen Sie dort, wo der Kommentar-Thread in der Gliederung erscheinen soll, und klicken Sie auf die violette Schaltfläche **+** (Inhalt hinzufügen).
3. Wählen Sie **Content Market**. Das Content-Market-Panel listet alle genehmigten LTI-Tools und Building-Block-Platzierungen Ihrer Institution auf.
4. Suchen Sie die Kachel **FastComments** und klicken Sie darauf. Blackboard erstellt ein Inhaltselement an der Position, an der Sie das **+**-Menü geöffnet haben.
5. Das Element erscheint standardmäßig als Eintrag „Visible to students" in der Gliederung für Dozenten, die **Hide from students** als persönliche Standardeinstellung deaktiviert haben. Wenn Ihre Standardeinstellung **Hidden** ist, wird das Element versteckt erstellt, und Sie ändern den Sichtbarkeitsumschalter in der Elementzeile, wann immer Sie bereit sind.
6. Um das Element umzubenennen, klicken Sie auf den Titel in der Gliederung und geben Sie eine neue Bezeichnung ein. Der Titel, den Studierende in der Gliederung sehen, ist unabhängig vom FastComments-Thread-Identifikator, daher ist das Umbenennen jederzeit sicher.

Wenn Sie **Content Market** nicht als Option sehen, hat Ihre Institution die Platzierung ausgeblendet. Sie erreichen dieselbe Auswahl auch über **More tools** im selben **+**-Menü unter der Gruppe **LTI Tools**.

#### Original Course View

Original Course View wird in Learn SaaS weiterhin unterstützt und bleibt die primäre Erfahrung für selbst gehostete Learn-9.1-Sites auf der Q4-2024-CU-Release-Linie.

1. Öffnen Sie den Kurs und wechseln Sie in einen **Content Area** (z. B. den Standardbereich **Information** oder **Content** im Kursmenü).
2. Aktivieren Sie **Edit Mode** mit dem Schalter oben rechts auf der Seite.
3. Klicken Sie in der Aktionsleiste auf **Build Content**.
4. Klicken Sie im Untermenü **Learning Tools** auf **FastComments**. Das Untermenü Learning Tools wird nach der Registrierung des Tools durch einen Administrator aus den LTI-1.3-Tool-Platzierungen befüllt. Wenn Sie es nicht sehen, beachten Sie den Abschnitt zu Stolpersteinen unten.
5. Legen Sie im Formular **Create FastComments** fest:
   - **Name**: die Bezeichnung, die Studierende im Inhaltsbereich sehen.
   - **Description**: optionaler Text, der über dem eingebetteten Thread angezeigt wird.
   - **Permit Users to View this Content**: Ja/Nein-Verfügbarkeitsschalter.
   - **Track Number of Views**: aktivieren Sie dies, wenn Sie die Blackboard-Statistiken zu Aufrufen pro Element möchten. FastComments führt seine eigene Analyse unabhängig davon durch.
   - **Date and Time Restrictions**: optionale Fenster für **Display After** / **Display Until**.
6. Absenden. Das Tool erscheint als klickbares Element im Inhaltsbereich.

#### Einbetten innerhalb eines Elements oder Dokuments

In beiden Kursansichten betten Dozenten FastComments inline im Textkörper eines Elements, Dokuments oder eines beliebigen Rich-Text-Felds über die LTI-Advantage-Schaltfläche des Content-Editors ein.

Ultra Course View:

1. Erstellen oder bearbeiten Sie ein **Document**.
2. Klicken Sie im Dokumentkörper an der Stelle, an der der Thread erscheinen soll, auf **Add content**.
3. Öffnen Sie in der Editor-Symbolleiste das Menü **Insert content** und klicken Sie auf **Content Market** (der Einstiegspunkt für LTI Advantage / Deep Linking).
4. Wählen Sie **FastComments**. FastComments fragt nach einem Kommentar-Stil: Behalten Sie **Comments** bei, oder wählen Sie **Collab Chat** (oder **Collab Chat + Comments**) und fügen Sie eine Lektüre ein. Klicken Sie auf **Add**, und Blackboard fügt einen eingebetteten Block an der Cursorposition in den Dokumentkörper ein. Siehe [Kommentar-Stile](#lti-commenting-styles).
5. Speichern Sie das Dokument. Studierende sehen den Thread beim Scrollen inline gerendert.

Original Course View:

1. Bearbeiten Sie ein beliebiges Element mit einem Rich-Text-Körper.
2. Klicken Sie in der Symbolleiste des Content-Editors auf das Plus-Symbol **Add Content** und wählen Sie **Content Market** (in älteren Q4-2024-CUs als **Add Content from External Tool** bezeichnet).
3. Wählen Sie **FastComments**, wählen Sie einen Kommentar-Stil und klicken Sie auf **Add**. Der Editor fügt einen Platzhalterblock ein, der auf die Deep-Linked-Ressource verweist.
4. Senden Sie das Element ab.

Jede Deep-Link-Einbettung erzeugt einen eigenen FastComments-Thread, sodass ein Element mit zwei eingebetteten FastComments-Blöcken zwei unabhängige Kommentarströme hat.

#### Sichtbarkeit, Freigabebedingungen und Gruppenbeschränkungen

FastComments-Inhaltselemente verhalten sich in Bezug auf die darüber gelegten Zugriffssteuerungsregeln wie jedes andere Blackboard-Inhaltselement.

- Ultra: Klicken Sie auf den Sichtbarkeitsselektor in der Zeile (**Visible to students**, **Hidden from students**, **Conditional availability**). Conditional availability unterstützt Datums-/Zeitfenster, Leistungsregeln gegen Notenbuch-Elemente und Mitgliedschaftsregeln gegen Kursgruppen.
- Original: Öffnen Sie das Kontextmenü des Elements und wählen Sie **Adaptive Release** oder **Adaptive Release: Advanced**, um das Tool nach Datum, Mitgliedschaft, Note oder Überprüfungsstatus einzuschränken. Verwenden Sie **Set Group Availability** am Element, um es auf bestimmte Kursgruppen zu beschränken.

FastComments respektiert, was die Blackboard-Sperre entscheidet. Wenn Blackboard das Element für einen Studierenden ausblendet, findet der LTI-Start für diesen Studierenden nie statt, und er erscheint nicht in der Moderatoren-Ansicht.

#### Verhalten des Notenbuchs

FastComments meldet keine Noten über LTI Advantage Assignment and Grade Services zurück. Es wird automatisch keine Notenspalte für FastComments-Inhaltselemente erstellt.

Wenn Ihr Blackboard-Mandant so konfiguriert ist, dass für jedes neue Inhaltselement unabhängig von den Bewertungs-Metadaten automatisch eine Notenbuch-Spalte erstellt wird, erscheint dennoch eine leere Spalte. So blenden Sie sie aus:

- Ultra: Öffnen Sie das **Gradebook**, klicken Sie auf den Spaltenkopf, wählen Sie **Edit** und deaktivieren Sie **Show to students** sowie **Include in calculations**. Oder verwenden Sie **Delete**, wenn Ihre Institution das Löschen von Spalten für nicht bewertete Elemente erlaubt.
- Original: Öffnen Sie das **Grade Center**, klicken Sie auf das Chevron der Spalte, wählen Sie **Hide from Users (on/off)** und optional **Hide from Instructor View** unter **Column Organization**.

#### Was Studierende sehen

Wenn ein Studierender das FastComments-Element öffnet oder zu einem eingebetteten Block scrollt:

1. Blackboard startet die LTI-1.3-Nachricht an FastComments. Der Studierende wird über SSO mit seiner Blackboard-Identität (Name, E-Mail, Avatar, Rolle) angemeldet, ohne ein Anmeldeformular zu sehen.
2. Der Kommentar-Thread wird im iframe gerendert. Thread-Struktur, Antworten, Erwähnungen und Reaktionen sind alle verfügbar, basierend auf den in FastComments konfigurierten Kommentar-Widget-Einstellungen.
3. Ihre Kommentare werden ihrem Blackboard-Konto zugeordnet. Wenn der Studierende später seinen Namen oder sein Foto in Blackboard ändert, aktualisiert der nächste Start das FastComments-Profil.

Rollenzuordnung von Blackboard zu FastComments:

- **System Administrator** und **Course Builder** werden zu FastComments **admin** zugeordnet.
- **Instructor** und **Teaching Assistant** werden zu FastComments **moderator** zugeordnet.
- **Student**, **Guest** und **Observer** werden zu FastComments **commenter** zugeordnet.

Moderatoren sehen Moderationssteuerungen (Anpinnen, Ausblenden, Sperren, Löschen) inline an jedem Kommentar im Thread.

#### Öffentlichen Zugriff sperren (empfohlen)

Standardmäßig sind FastComments-Kommentardaten öffentlich lesbar. Jeder, der die URL eines Threads oder einen API-Endpunkt erraten kann, kann dessen Kommentare ansehen, sogar außerhalb von Blackboard. Für Kursdiskussionen möchten Sie die Ansicht fast sicher auf eingeschriebene Studierende beschränken.

Öffnen Sie Ihre <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">Widget-Anpassungsseite</a> und erstellen Sie eine Regel mit aktiviertem **Require SSO To View Comments**, und setzen Sie dann die Sicherheitsstufe auf **Secure SSO**, sodass Threads nur über den signierten LTI-Start geladen werden können.

Siehe [Schutz von Kommentar-Threads mit Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) für die vollständige Anleitung, einschließlich wie die Regel auf eine einzelne Domain oder Seite beschränkt wird.

#### Thread-Abgrenzung

FastComments grenzt jeden Thread durch **(Blackboard-Host, Kurs-ID, Resource-Link-ID)** ab. Zwei FastComments-Elemente im selben Kurs erzeugen zwei Threads. Dasselbe Element, das über zwei Kurs-Shells kopiert wird (z. B. durch Kurskopie), erzeugt zwei Threads, da Blackboard während der Kopie eine neue Resource-Link-ID vergibt. Um einen gemeinsamen Thread über Kurskopien hinweg beizubehalten, verwenden Sie Deep Linking mit einer expliziten Thread-URN, die in FastComments konfiguriert ist, bevor Sie die Kopie starten.

#### Blackboard-spezifische Stolpersteine

**FastComments-Kachel fehlt im Build-Content-Menü (Original) oder Content Market (Ultra).** Der Administrator hat das Tool genehmigt, aber eine Institution-Richtlinie blockiert die relevante Platzierung. Gehen Sie zu **Administrator Panel** > **Integrations** > **LTI Tool Providers**, bearbeiten Sie den FastComments-Eintrag und bestätigen Sie, dass sowohl **Course Content Tool** (Original) als auch **Course Content Tool - allow students** / **Deep Linking content tool** (Ultra) Platzierungen aktiviert sind. Speichern und aktualisieren Sie die Kursseite.

**Fehler „Tool not configured for this context" oder „Tool is not deployed" beim Start.** Der bei der dynamischen Registrierung registrierte Deployment-Bereich stimmt nicht mit dem Institution-Kontext überein, zu dem der Kurs gehört. Überprüfen Sie im Tool-Provider-Eintrag von Blackboard, ob die **Deployment ID** mit dem übereinstimmt, was FastComments auf seiner LTI-1.3-Konfigurationsseite für diesen Mandanten anzeigt. Wenn sie abweichen, löschen Sie die Platzierung und führen Sie die dynamische Registrierung über eine neue Registrierungs-URL erneut durch (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">hier abrufen</a>).

**Iframe-Höhe wirkt fest oder Inhalt wird abgeschnitten.** Einige Blackboard-Mandanten werden mit einer strengen Content Security Policy ausgeliefert, die die standardmäßige LTI-iframe-resize-postMessage blockiert. FastComments sendet sowohl die Canvas-artige `lti.frameResize`-Nachricht als auch die IMS-spezifikationskonforme `org.imsglobal.lti.frameResize`-Nachricht, um die Kompatibilität zu maximieren, aber eine Mandanten-CSP-Überschreibung blockiert den Listener im übergeordneten Fenster. Bitten Sie Ihren Administrator zu bestätigen, dass `*.fastcomments.com` auf der LTI-Tool-Allowlist steht und dass kein benutzerdefinierter CSP-Header postMessage-Ereignisse entfernt. Die Größenänderung funktioniert dann ohne weitere Konfiguration.

**Kurskopie dupliziert Threads.** Die Blackboard-Kurskopie vergibt neue Resource-Link-IDs für LTI-Platzierungen, sodass kopierte Kurse mit leeren Threads beginnen. Dies ist erwartet. Wenn der kopierte Kurs den ursprünglichen Thread erben soll, richten Sie vor dem Kopieren Deep Linking mit einer expliziten Thread-URN ein, oder kontaktieren Sie den FastComments-Support, um Thread-IDs in großen Mengen neu zuzuordnen.

**Studierender sieht einen generischen Blackboard-Fehler beim Start.** Die Ursache ist ein fehlender oder veralteter `email`-Claim. Bestätigen Sie, dass in der Institution-Richtlinie für FastComments **Role**, **Name** und **Email Address** unter **User Fields to Send** aktiviert sind. Speichern Sie, und starten Sie dann in einer frischen Browser-Sitzung erneut.