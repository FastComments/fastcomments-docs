Sobald FastComments bei der Plattform registriert ist, fügen Dozenten es über die Standard-External-Tool-Workflows der Plattform zu Kursinhalten hinzu. Diese Seite behandelt Sakai 23.x und Schoology Enterprise.

#### Öffentlichen Zugriff sperren (empfohlen)

Standardmäßig sind die Kommentardaten von FastComments auf beiden Plattformen öffentlich lesbar. Jeder, der die URL eines Threads oder einen API-Endpunkt erraten kann, kann die Kommentare einsehen – auch außerhalb von Sakai oder Schoology. Für Kursdiskussionen möchten Sie die Ansicht mit ziemlicher Sicherheit auf eingeschriebene Studierende beschränken.

Öffnen Sie Ihre <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">Widget-Anpassungsseite</a> und erstellen Sie eine Regel mit aktiviertem **Require SSO To View Comments**, und stellen Sie dann die Sicherheitsstufe auf **Secure SSO**, damit Threads nur über den signierten LTI-Start geladen werden können.

Eine vollständige Anleitung, einschließlich der Einschränkung der Regel auf eine einzelne Domain oder Seite, finden Sie unter [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments).

#### Sakai

**1. FastComments zu einer Site hinzufügen**

Der Site-Verwalter aktiviert das Tool pro Site:

1. Öffnen Sie die Site und klicken Sie in der linken Navigation auf **Site Info**.
2. Klicken Sie auf **Manage Tools**.
3. Scrollen Sie zur Liste **External Tools** und aktivieren Sie **FastComments**.
4. Klicken Sie auf **Continue**, prüfen Sie die Tool-Liste und klicken Sie dann auf **Finish**.

FastComments erscheint nun als Eintrag in der linken Navigation der Site.

**2. Den Eintrag in der linken Navigation neu anordnen**

Gehen Sie zu **Site Info** > **Tool Order**. Ziehen Sie **FastComments** an die gewünschte Position und klicken Sie auf **Save**. Auf diesem Bildschirm können Sie auch das Navigationslabel umbenennen und es für Studierende ausblenden.

**3. Inline in eine Lessons-Seite einbetten**

Um FastComments direkt in eine Lessons-Seite einzubetten, anstatt es als eigenständiges Tool in der linken Navigation zu verwenden:

1. Öffnen Sie das Tool **Lessons** in der Site.
2. Klicken Sie auf **Add Content** > **Add External Tool**.
3. Wählen Sie **FastComments** aus der Liste.
4. Wenn FastComments bei der Registrierung Deep Linking angezeigt hat, öffnet Sakai den Stil-Auswahlbildschirm für FastComments-Kommentare: Behalten Sie **Comments** bei, oder wählen Sie **Collab Chat** (oder **Collab Chat + Comments**), fügen Sie eine Lektüre ein und klicken Sie dann auf **Add**. Wenn Deep Linking nicht angezeigt wurde, fügt Sakai einen Standard-Startlink mit Kommentaren ein.
5. Speichern Sie das Lessons-Element.

Jede eingebettete Instanz erhält einen eigenen Thread, der auf diesen Ressourcenlink beschränkt ist.

**4. Berechtigungen für den Studierendenzugriff anpassen**

Sakai steuert den Start externer Tools über Realms. Um zu bestätigen, dass Studierende FastComments starten können:

1. Melden Sie sich als Sakai-Administrator an und öffnen Sie **Administration Workspace** > **Realms**.
2. Öffnen Sie das relevante Realm (z. B. `!site.template.course` oder das spezifische Site-Realm).
3. Bestätigen Sie, dass die Rolle `access` über `lti.launch` verfügt und dass die Rollenberechtigungen in der Gruppe **external.tools** gewährt sind.
4. Speichern Sie das Realm.

Für Overrides auf Site-Ebene kann der Verwalter die Tool-Sichtbarkeit pro Rolle über **Site Info** > **Tool Order** anpassen, indem er FastComments pro Rolle ausblendet oder einblendet.

**5. Was Studierende sehen**

Studierende klicken auf das FastComments-Element in der linken Navigation (oder scrollen zum eingebetteten Lessons-Block) und gelangen direkt in die Thread-Ansicht der Kommentare. SSO erfolgt automatisch: Sakai übermittelt die Identität des Nutzers im LTI-Start, und FastComments meldet ihn unter seinem Sakai-Konto an.

Rollenzuordnung:

- Sakai `Instructor` -> FastComments-Moderator
- Sakai `Admin` (Admin im Administration Workspace) -> FastComments-Administrator
- Sakai `Student` / `access` -> FastComments-Kommentator

**6. Sakai-Stolpersteine**

- **Tool in Manage Tools nicht sichtbar.** Wenn FastComments nicht in der External Tools-Liste erscheint, muss der Sakai-Administrator die Tool-Registrierung öffnen (**Administration Workspace** > **External Tools** > **FastComments**) und **Stealthed** auf `false` setzen. Stealthed-Tools sind in der pro-Site-Auswahl von Manage Tools verborgen.
- **Starts brechen in Browsern mit geteilter Sitzung.** Sakais Portal-CSRF-Token ist an die Browser-Sitzung gebunden. Wenn ein Studierender in zwei Sakai-Sites in verschiedenen Tabs angemeldet ist oder eine abgelaufene Sitzung hat, gibt der Start einen 403 zurück. Lösung: Andere Sakai-Tabs schließen, abmelden, wieder anmelden und neu starten. Administratoren können auch `sakai.csrf.token.cache.ttl` erhöhen, wenn dies clusterweit auftritt.
- **Frame-Einbettung.** Bestätigen Sie, dass `lti.frameheight` in `sakai.properties` groß genug ist (600 oder höher), damit der Kommentar-Thread nicht innerhalb einer Lessons-Seite abgeschnitten wird.

#### Schoology

Schoology Enterprise hat zwei Installationsszenarien. Bestätigen Sie, welches zutrifft, bevor Sie das Tool zu einem Kurs hinzufügen.

**1. Zwei Installationsszenarien**

- **(a) Installation auf Enterprise-Ebene.** Der Schoology-Systemadministrator hat FastComments auf Organisationsebene installiert und es allen Kursen oder bestimmten Kursvorlagen zugewiesen. Dozenten überspringen die Installation und gehen direkt zu „Add Materials".
- **(b) Selbstinstallation durch den Dozenten.** Der Dozent installiert das Tool in einem einzelnen Kurs über **Course Options** > **External Tools** > **Install LTI Apps**. Die Selbstinstallation erfordert, dass der Systemadministrator die FastComments-App zuvor auf Organisationsebene genehmigt hat.

**2. FastComments als Kursmaterial hinzufügen**

Innerhalb des Kurses:

1. Öffnen Sie den Kurs und gehen Sie zu **Materials**.
2. Klicken Sie auf **Add Materials** > **Add File/Link/External Tool**.
3. Wählen Sie **External Tool**.
4. Wählen Sie **FastComments** aus der Liste der registrierten Tools.
5. Legen Sie einen **Name** fest (dies sehen die Studierenden in der Materialliste) und optional eine **Description**.
6. Lassen Sie **Enable Grading** (Notenrückgabe) **AUS**. FastComments meldet keine Noten an Schoology zurück, daher erzeugt die Aktivierung der Notenrückgabe eine leere Notenbuchspalte.
7. Klicken Sie auf **Submit**.

Das Material erscheint nun in der Kursmaterialliste und öffnet beim Klicken den FastComments-Thread.

**3. Inline-Einbettung über den Rich-Text-Editor**

Wenn der Systemadministrator bei der Registrierung die Deep-Linking-Platzierung für FastComments aktiviert hat, können Dozenten den Kommentar-Thread in jedes Rich-Text-Feld einbetten (Aufgabenanweisungen, Seiteninhalte, Diskussionsaufforderungen):

1. Öffnen Sie den Rich-Text-Editor auf der Zielseite.
2. Klicken Sie auf das **External Tool**-Symbol (Puzzleteil) in der Symbolleiste.
3. Wählen Sie **FastComments**.
4. Wählen Sie im Stil-Auswahlbildschirm für FastComments-Kommentare **Comments** oder einen Collab-Chat-Stil, fügen Sie eine Lektüre ein und klicken Sie dann auf **Add**. Siehe [Commenting Styles](#lti-commenting-styles).
5. Speichern Sie die Seite.

Wenn die External-Tool-Schaltfläche im Rich-Text-Editor nicht erscheint, ist Deep Linking für dieses Tool auf diesem Tenant deaktiviert. Siehe die Stolpersteine unten.

**4. Sichtbarkeit und Abschnittszuweisungen**

Schoology steuert die Tool-Verfügbarkeit pro Abschnitt über Course Options:

1. Klicken Sie im Kurs auf **Course Options** > **External Tools**.
2. Für jede installierte LTI-App steuern Sie, ob sie für alle Abschnitte des Kurses oder für bestimmte Abschnitte verfügbar ist.
3. Um FastComments auf bestimmte Abschnitte zu beschränken, deaktivieren Sie die Abschnitte, die das Tool nicht sehen sollen.
4. Die Abschnittsebene steuert auch, welche Abschnitte den Eintrag **Add Materials** > **External Tool** für FastComments sehen.

**5. Was Studierende sehen**

Studierende klicken auf das FastComments-Material (oder scrollen zur Inline-Einbettung) und gelangen zur Thread-Diskussion. SSO erfolgt automatisch über den Schoology-LTI-Start unter ihrem Schoology-Konto.

Rollenzuordnung:

- Schoology `Administrator` -> FastComments-Administrator
- Schoology `Instructor` -> FastComments-Moderator
- Schoology `Student` -> FastComments-Kommentator

**6. Schoology-Stolpersteine**

- **Nur Enterprise.** Persönliche und kostenlose Schoology-Konten können keine LTI-1.3-Tools installieren. Wenn Ihr Tenant im Free-Tarif ist, fehlt die Option **External Tools** in Course Options. Wechseln Sie zu Schoology Enterprise, um FastComments zu verwenden.
- **Deep Linking standardmäßig pro Tenant deaktiviert.** Einige Schoology-Tenants beschränken die Deep-Linking-Platzierung auf Organisationsebene. In diesem Fall sehen Dozenten nur den Ablauf **Add Materials** > **External Tool** und nicht die External-Tool-Schaltfläche im Rich-Text-Editor. Um die Inline-Einbettung zu aktivieren, geht der Systemadministrator zu **System Settings** > **Integration** > **LTI 1.3** > **FastComments**, aktiviert die Platzierung **Content Item / Deep Linking** und speichert.
- **Override der Abschnittszuweisung.** Wenn FastComments auf Enterprise-Ebene zugewiesen ist, der Dozent es aber in **Add Materials** nicht sieht, ist der Abschnitt des Kurses von der Zuweisung auf Organisationsebene ausgeschlossen. Bitten Sie den Systemadministrator, den Abschnitt zur FastComments-App-Zuweisung hinzuzufügen.
- **Materialname vs. Thread-Identität.** Das Umbenennen des Materials in Schoology verschiebt den Kommentar-Thread nicht. Threads sind an die LTI-Ressourcenlink-ID gebunden, daher bleibt bei einer Umbenennung derselbe Thread erhalten; das Löschen und Neuerstellen des Materials erzeugt einen neuen, leeren Thread.