Diese Seite behandelt das Hinzufügen von FastComments zu einem Brightspace-Kurs, nachdem ein Administrator das Tool registriert und ein Deployment erstellt hat. Wenn das Tool noch nicht registriert ist, lesen Sie zuerst die D2L-Registrierungsanleitung.

<div class="screenshot white-bg">
    <div class="title">FastComments als Unit-Topic in Brightspace eingebettet</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="FastComments läuft innerhalb einer Brightspace-Unit, mit Thread-Kommentaren und einer @-Erwähnungsauswahl" />
</div>

Brightspace bietet zwei Inhaltserstellungserfahrungen: **Classic Content** und das **New Content Experience** (auch **Lessons** genannt). Beide bieten FastComments an, aber die Menüpfade unterscheiden sich. Jeder Abschnitt unten behandelt beide, wo sie abweichen.

#### Das FastComments-Tool finden

Das FastComments-Tool erscheint an zwei Stellen innerhalb eines Kursinhalts-Editors:

1. Die Aktivitätsauswahl, erreichbar über die Schaltfläche **Add Existing** eines Moduls/Units (in älteren Brightspace-Versionen als **Add Existing Activities** beschriftet). FastComments erscheint in aktuellen Brightspace-Versionen direkt in der Auswahl; ältere Versionen verschachteln es unter einem **External Learning Tools**-Untermenü. Beide Wege fügen FastComments als eigenständiges Topic hinzu.
2. Der **Insert Stuff**-Dialog innerhalb des HTML-Editors, unter **LTI Advantage**. Dies bettet FastComments inline in ein HTML-Topic über den LTI-Deep-Linking-Flow ein.

Wenn FastComments in keiner der Auswahlen erscheint, ist das Deployment für die Org-Einheit, die den Kurs enthält, nicht aktiviert. Bitten Sie Ihren Brightspace-Administrator, **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments-Tool > **View Deployments** zu öffnen, das Deployment zu öffnen und die Org-Einheit des Kurses (oder eine übergeordnete Org-Einheit) unter **Org Units** hinzuzufügen.

#### FastComments als Topic in einem Modul hinzufügen

Classic Content:

1. Öffnen Sie den Kurs und klicken Sie in der Navbar auf **Content**.
2. Wählen Sie das Modul aus, das die Diskussion enthalten soll (oder erstellen Sie eines über **Add a module**).
3. Klicken Sie auf **Add Existing** (älteres Brightspace: **Add Existing Activities** > **External Learning Tools**).
4. Klicken Sie in der Auswahl auf **FastComments**. Brightspace erstellt ein Topic im Modul und bringt Sie zurück zur Inhaltsansicht.
5. Klicken Sie auf das neue Topic. Benennen Sie es mit dem Inline-Titel-Editor in etwas Beschreibendes wie `FastComments Discussion` um.

New Content Experience (Lessons):

1. Öffnen Sie den Kurs und klicken Sie auf **Content**.
2. Öffnen Sie die Unit und Lektion, die die Diskussion enthalten soll.
3. Klicken Sie auf **Add** > **Existing Activity** und wählen Sie **FastComments** (älteres Brightspace: verschachtelt unter **External Learning Tools**).
4. Die Aktivität wird zur Lektion hinzugefügt.
5. Klicken Sie auf den Aktivitätstitel, um ihn umzubenennen.

Wenn ein Benutzer (Dozent oder Student) das Topic zum ersten Mal öffnet, initialisiert FastComments den Thread für diese Ressourcenverknüpfung. Der Thread ist an die Ressourcenverknüpfungs-ID gebunden, sodass das Umbenennen oder Verschieben des Topics nicht ändert, welcher Thread geladen wird.

#### FastComments inline in ein HTML-Topic einbetten

Verwenden Sie diesen Flow, wenn Kommentare unterhalb einer Lektüre, eines Videos oder anderer Inhalte auf derselben Topic-Seite erscheinen sollen, anstatt als separates Topic.

1. Öffnen oder erstellen Sie ein HTML-Topic im Modul/in der Lektion.
2. Klicken Sie auf **Edit HTML**, um den Brightspace-HTML-Editor zu öffnen.
3. Platzieren Sie den Cursor dort, wo der Kommentar-Thread erscheinen soll.
4. Klicken Sie auf die Schaltfläche **Insert Stuff** (Puzzleteil-Symbol in der Editor-Symbolleiste).
5. Scrollen Sie im Insert Stuff-Dialog zu **LTI Advantage** und klicken Sie auf **FastComments**.
6. FastComments fragt nach einem Kommentar-Stil. Behalten Sie **Comments** für einen Kommentar-Thread bei, oder wählen Sie **Collab Chat** (oder **Collab Chat + Comments**) und fügen Sie eine Lektüre ein, die Studenten hervorheben und inline diskutieren können. Klicken Sie auf **Add**. Siehe [Kommentar-Stile](#lti-commenting-styles).
7. Brightspace kehrt zum HTML-Editor mit einem Platzhalterblock zurück, der den LTI-Start darstellt. Klicken Sie auf **Save and Close** beim Topic.

Wenn das Topic geladen wird, ersetzt Brightspace den Platzhalter durch einen iframe, der FastComments automatisch über LTI startet. Studenten sehen den Diskussionsthread inline.

Ein einzelnes HTML-Topic kann mehrere Deep-Linked-FastComments-Einbettungen enthalten. Jede Einbettung erhält ihren eigenen Thread, da jeder Deep Link eine eigene Ressourcenverknüpfungs-ID erzeugt.

#### Modul-Topic vs. Inline-Quicklink

Wählen Sie den **Modul-Topic**-Ansatz, wenn:

- Die Diskussion die Hauptaktivität für diesen Schritt im Modul ist.
- Sie möchten, dass das Topic im Inhaltsverzeichnis von Brightspace, in der Fortschrittsverfolgung und im Class Progress erscheint.

Wählen Sie den **Inline-Einbettungs**-Ansatz, wenn:

- Kommentare unterhalb anderer Inhalte auf derselben Seite sitzen sollen.
- Sie kein separates, fortlaufend verfolgbares Element im Inhaltsverzeichnis wünschen.

#### Sichtbarkeit, Entwurf und Freigabebedingungen

Ein neues FastComments-Topic ist standardmäßig für Studenten sichtbar. Um es während der Einrichtung auszublenden:

1. Klicken Sie im Inhaltseditor auf den Topic-Titel (Classic) oder auf das Drei-Punkte-Menü der Aktivität (New Content Experience).
2. Setzen Sie den Status auf **Draft** (Classic) oder schalten Sie **Visibility** aus (New Content Experience).

Entwurfs-Topics sind für Studenten unsichtbar. Dozenten und TAs sehen sie weiterhin mit einem „Draft"-Badge.

Um das Topic auf eine bestimmte Gruppe oder Sektion zu beschränken:

1. Öffnen Sie das Topic.
2. Klicken Sie auf das Topic-Titel-Menü > **Edit Properties In-place** (Classic) oder **Edit** > **Restrictions** (New Content Experience).
3. Klicken Sie unter **Release Conditions** auf **Create**.
4. Wählen Sie **Group enrollment** oder **Section enrollment**, wählen Sie die Gruppe/Sektion aus und speichern Sie.

Freigabebedingungen stapeln sich mit der eigenen Rollenzuordnung von FastComments. Studenten, die das Topic nicht sehen können, erhalten keinen LTI-Start.

#### Was Studenten beim ersten Start sehen

Wenn ein Student auf das Topic klickt (oder ein HTML-Topic mit einer Einbettung lädt):

1. Brightspace führt den LTI-1.3-Start im Hintergrund durch.
2. FastComments erhält Name, E-Mail, Avatar-URL und LMS-Rolle des Studenten und meldet ihn automatisch an. Es gibt keine FastComments-Anmeldeaufforderung.
3. Der Kommentar-Thread für diese Ressourcenverknüpfung wird innerhalb des Brightspace-iframes gerendert.

Rollenzuordnung beim Start:

- Brightspace `Administrator` wird zu einem FastComments **admin** für den Thread (vollständige Moderations-, Lösch-, Sperr- und Konfigurationszugriff).
- Brightspace `Instructor` wird zu einem FastComments **moderator** (anpinnen, ausblenden, löschen, sperren).
- Alle anderen Rollen (`Learner`, `TeachingAssistant` usw.) werden zu Standard-Kommentatoren.

Kommentare werden dem Brightspace-Konto des Studenten zugeordnet. Wenn der Student seinen Namen oder Avatar in Brightspace ändert, synchronisiert der nächste LTI-Start die Änderung.

#### Öffentlichen Zugriff sperren (empfohlen)

Standardmäßig sind FastComments-Kommentardaten öffentlich lesbar. Jeder, der die URL oder den API-Endpunkt eines Threads erraten kann, kann dessen Kommentare anzeigen, sogar außerhalb von Brightspace. Für Kursdiskussionen möchten Sie die Ansicht fast sicher auf eingeschriebene Lernende beschränken.

Öffnen Sie Ihre <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">Widget-Anpassungsseite</a> und erstellen Sie eine Regel mit aktiviertem **Require SSO To View Comments**, und setzen Sie dann die Sicherheitsstufe auf **Secure SSO**, damit Threads nur über den signierten LTI-Start geladen werden können.

Siehe [Schutz von Kommentar-Threads mit Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) für die vollständige Anleitung, einschließlich wie die Regel auf eine einzelne Domain oder Seite beschränkt wird.

#### Iframe-Höhe und Größenänderung

FastComments sendet die `org.imsglobal.lti.frameResize`-postMessage bei jedem Thread-Rendering und bei Inhaltsänderungen (neuer Kommentar, Antworten ausklappen). Brightspace lauscht auf diese Nachricht und passt die iframe-Höhe an, damit der Thread nicht abgeschnitten wird und keine innere Scrollleiste angezeigt wird.

Wenn der iframe auf einer festen, kurzen Höhe bleibt:

- Bestätigen Sie, dass der Kurs über HTTPS geladen wird. Der postMessage-Listener von Brightspace lehnt Mixed-Content-Frames ab.
- Bestätigen Sie, dass keine Browser-Erweiterung den postMessage-Kanal blockiert.
- Bei Inline-Einbettungen in einem HTML-Topic darf das umgebende HTML den iframe nicht in einen Container mit fester Höhe einschließen. Entfernen Sie jegliches Inline-`style="height: ..."` vom übergeordneten Element.

#### Brightspace-spezifische Stolpersteine

**Tool erscheint nicht in der Add-Existing-Auswahl.** Das Deployment ist für die Org-Einheit dieses Kurses nicht aktiviert. Ein Administrator muss die Org-Einheit (oder eine übergeordnete) zur **Org Units**-Liste des Deployments hinzufügen. Die Tool-Registrierung allein reicht nicht aus; das Deployment legt fest, welche Kurse das Tool sehen.

**`deployment_id`-Konflikt beim Start.** FastComments pinnt die erste `deployment_id`, die es für eine Registrierung sieht (TOFU). Wenn ein Administrator das ursprüngliche Deployment löscht und ein neues erstellt, werden Starts vom neuen Deployment mit einem Deployment-Mismatch-Fehler abgelehnt. Die Lösung ist, FastComments neu zu registrieren (neue Registrierungs-URL generieren (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">hier abrufen</a>) und die dynamische Registrierung erneut ausführen); der alte Konfigurationseintrag wird ersetzt.

**Tool startet, zeigt aber „Invalid LTI launch".** Der Kurs befindet sich in einer anderen Tenant/Org-Struktur als das Deployment abdeckt, oder das Deployment wurde nach der Registrierung deaktiviert. Überprüfen Sie erneut den **Enabled**-Schalter unter **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments und die Org-Einheitenliste des Deployments.

**Namen und Rollen fehlen in FastComments.** Brightspace sendet LTI-Starts mit Names and Role Provisioning Services (NRPS)-Claims. Wenn ein Kurs von einem älteren LTI-1.1-Link aktualisiert wurde, fehlen dem Start die `name`- und `email`-Claims. Fügen Sie das FastComments-Topic über **Add Existing** erneut hinzu (migrieren Sie nicht den alten Link), damit der Start LTI 1.3 verwendet.

**Einbettung zeigt einen Anmeldebildschirm statt Auto-SSO.** Das HTML-Topic wurde als einfacher `<iframe>` eingefügt, der auf FastComments zeigt, anstatt über **Insert Stuff** > **LTI Advantage**. Einfache iframes überspringen den LTI-Start und landen auf der öffentlichen FastComments-Seite. Löschen Sie den iframe und fügen Sie ihn über den Insert Stuff-Flow erneut ein.