#### Wie Kommentare in Ihren Kursen erscheinen

Sobald die LTI-Integration aktiviert und die External App installiert ist, funktioniert FastComments automatisch basierend auf den von Ihnen konfigurierten Placements:

#### Aufgabenansicht

Wenn das Placement **Assignment View** aktiviert ist, erscheinen Kommentare automatisch unter jeder Aufgabe im Kurs. Studierende und Dozierende sehen einen threaded Kommentarbereich, wenn sie eine Aufgabe aufrufen. Es ist keine zusätzliche Einrichtung pro Aufgabe erforderlich.

Jede Aufgabe erhält ihren eigenen separaten Kommentar-Thread.

#### Rich Content Editor Button

Wenn das Placement **Editor Button** aktiviert ist, können Dozierende FastComments zu jedem Inhalt hinzufügen, der den Rich Content Editor verwendet:

1. Bearbeiten Sie eine **Seite**, ein **Quiz** oder eine **Ankündigung**.
2. Klicken Sie in der Symbolleiste des Rich Content Editors auf die Schaltfläche **FastComments**.
3. Wählen Sie einen Kommentarstil: **Comments**, **Collab Chat** oder **Collab Chat + Comments**. Geben Sie bei den Collab-Chat-Stilen der Lektüre einen Titel und fügen Sie ihren Text ein. Siehe [Kommentarstile](#canvas-lms-commenting-styles).
4. Klicken Sie auf **Add**. FastComments wird in den Inhalt eingebettet.
5. Speichern Sie die Seite.

Wenn Studierende die Seite aufrufen, lädt das eingebettete FastComments mit einem Thread, der für diese Seite einzigartig ist.

**Sehen Sie stattdessen einen FastComments-Link?** Vor Dezember 2026 fügte die Editor-Schaltfläche einen Link zur Diskussion ein, anstatt sie einzubetten. Diese Links funktionieren weiterhin: Studierende können die Diskussion darüber öffnen. Um sie in die Seite einzubetten, fügen Sie FastComments erneut mit der Editor-Schaltfläche hinzu. Der eingebettete Thread ist ein neuer, bewahren Sie also den alten Link, wenn er bereits eine Diskussion enthält, die Studierende weiterhin finden sollen.

#### Module

Dozierende können FastComments auch als Modulelement hinzufügen, was die übliche Methode ist, um eine Collab-Chat-Lektüre zuzuweisen:

1. Öffnen Sie die Seite **Module** des Kurses.
2. Klicken Sie auf **+** in einem Modul, um ein Element hinzuzufügen, und wählen Sie **External Tool**.
3. Klicken Sie in der Liste auf **FastComments**.
4. Wählen Sie einen Kommentarstil und geben Sie bei Collab Chat der Lektüre einen Titel und fügen Sie ihren Text ein. Klicken Sie auf **Add**.
5. Klicken Sie auf **Add Item**. Veröffentlichen Sie das Element, wenn Studierende es sehen sollen.

Canvas zeigt den Seitentitel des Modulelements aus dem Titel der Lektüre an. Studierende öffnen das Element und sehen die Lektüre mit angehängtem Collab Chat.

**Wird FastComments unter External Tool nicht aufgelistet?** Das Placement für Modulelemente wurde im Dezember 2026 hinzugefügt. Canvas liest die Placements eines Tools, wenn der Developer Key gespeichert wird, daher bieten zuvor erstellte Keys nur die Placements Assignment View und Editor Button an. Ein Canvas-Administrator kann es hinzufügen, indem er **Admin > Developer Keys** öffnet, den FastComments-Key bearbeitet und erneut speichert, damit Canvas die Konfiguration von Ihrer Configuration URL neu lädt. Wenn FastComments zuvor über Dynamic Registration installiert wurde, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">kontaktieren Sie uns</a> und wir helfen Ihnen, das Placement hinzuzufügen. Der Editor Button bietet in der Zwischenzeit bereits jeden Kommentarstil an.

#### Automatisches SSO

In jedem Placement werden Studierende automatisch über ihr Canvas-Konto angemeldet. Namen, E-Mails und Avatare werden über den LTI-Launch synchronisiert, eine separate Anmeldung ist nicht erforderlich.

#### Öffentlichen Zugriff sperren (Empfohlen)

Standardmäßig sind FastComments-Kommentardaten öffentlich lesbar. Jeder, der die URL eines Threads oder einen API-Endpunkt erraten kann, kann dessen Kommentare anzeigen, auch außerhalb von Canvas. Für Kursdiskussionen möchten Sie die Ansicht mit ziemlicher Sicherheit auf eingeschriebene Studierende beschränken.

Öffnen Sie Ihre <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">Widget-Anpassungsseite</a> und erstellen Sie eine Regel mit aktiviertem **Require SSO To View Comments**, und setzen Sie dann die Sicherheitsstufe auf **Secure SSO**, damit Threads nur über den signierten LTI-Launch geladen werden können.

Siehe [Schutz von Kommentar-Threads mit Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) für eine vollständige Anleitung, einschließlich wie Sie die Regel auf eine einzelne Domain oder Seite beschränken.