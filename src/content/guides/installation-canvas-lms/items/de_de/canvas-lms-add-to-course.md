#### So erscheinen Kommentare in Ihren Kursen

Sobald die LTI-Integration aktiviert und die External App installiert ist, funktioniert FastComments automatisch basierend auf den von Ihnen konfigurierten Platzierungen:

#### Aufgabenansicht

Wenn die Platzierung **Assignment View** aktiviert ist, erscheinen Kommentare automatisch unter jeder Aufgabe im Kurs. Studierende und Dozierende sehen einen Thread-basierten Kommentarbereich, wenn sie eine Aufgabe aufrufen. Es ist keine zusätzliche Einrichtung pro Aufgabe erforderlich.

Jede Aufgabe erhält ihren eigenen separaten Kommentar-Thread.

#### Rich Content Editor Button

Wenn die Platzierung **Editor Button** aktiviert ist, können Dozierende FastComments zu jedem Inhalt hinzufügen, der den Rich Content Editor verwendet:

1. Bearbeiten Sie eine **Seite**, ein **Quiz** oder eine **Ankündigung**.
2. Klicken Sie in der Symbolleiste des Rich Content Editors auf die Schaltfläche **FastComments**.
3. Wählen Sie einen Kommentarstil: **Comments**, **Collab Chat** oder **Collab Chat + Comments**. Geben Sie bei den Collab-Chat-Stilen dem Lesestück einen Titel und fügen Sie dessen Text ein. Siehe [Kommentarstile](#canvas-lms-commenting-styles).
4. Klicken Sie auf **Add**. FastComments wird in den Inhalt eingebettet.
5. Speichern Sie die Seite.

Wenn Studierende die Seite aufrufen, lädt das eingebettete FastComments mit einem Thread, der für diese Seite einzigartig ist.

#### Module

Dozierende können FastComments auch als Modulelement hinzufügen, was die übliche Methode ist, um ein Collab-Chat-Lesestück zuzuweisen:

1. Öffnen Sie die Seite **Modules** des Kurses.
2. Klicken Sie auf **+** in einem Modul, um ein Element hinzuzufügen, und wählen Sie **External Tool**.
3. Klicken Sie in der Liste auf **FastComments**.
4. Wählen Sie einen Kommentarstil und geben Sie bei Collab Chat dem Lesestück einen Titel und fügen Sie dessen Text ein. Klicken Sie auf **Add**.
5. Klicken Sie auf **Add Item**. Veröffentlichen Sie das Element, wenn Studierende es sehen sollen.

Canvas zeigt den Seitentitel des Modulelements aus dem Titel des Lesestücks an. Studierende öffnen das Element und sehen das Lesestück mit dem angehängten Collab Chat.

**Wird FastComments unter External Tool nicht aufgelistet?** Die Platzierung für Modulelemente wurde im Dezember 2026 hinzugefügt. Canvas liest die Platzierungen eines Tools beim Speichern des Developer Keys, daher bieten Schlüssel, die vor diesem Zeitpunkt erstellt wurden, nur die Platzierungen Assignment View und Editor Button an. Ein Canvas-Administrator kann diese hinzufügen, indem er **Admin > Developer Keys** öffnet, den FastComments-Schlüssel bearbeitet und erneut speichert, damit Canvas die Konfiguration von Ihrer Configuration URL neu lädt. Wenn FastComments vorher über Dynamic Registration installiert wurde, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">kontaktieren Sie uns</a> und wir helfen Ihnen, die Platzierung hinzuzufügen. Der Editor Button bietet in der Zwischenzeit bereits jeden Kommentarstil an.

#### Automatisches SSO

In jeder Platzierung werden Studierende automatisch über ihr Canvas-Konto angemeldet. Namen, E-Mails und Avatare werden über den LTI-Start synchronisiert; eine separate Anmeldung ist nicht erforderlich.

#### Öffentlichen Zugriff sperren (empfohlen)

Standardmäßig sind FastComments-Kommentardaten öffentlich lesbar. Jeder, der die URL eines Threads oder einen API-Endpunkt erraten kann, kann dessen Kommentare anzeigen – sogar außerhalb von Canvas. Für Kursdiskussionen möchten Sie die Ansicht mit Sicherheit auf eingeschriebene Studierende beschränken.

Öffnen Sie Ihre <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">Widget-Anpassungsseite</a> und erstellen Sie eine Regel mit aktiviertem **Require SSO To View Comments**, und setzen Sie dann die Sicherheitsstufe auf **Secure SSO**, damit Threads nur über den signierten LTI-Start geladen werden können.

Eine vollständige Anleitung finden Sie unter [Schützen von Kommentar-Threads mit Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments), einschließlich der Einschränkung der Regel auf eine einzelne Domain oder Seite.