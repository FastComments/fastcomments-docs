Kajabi-Webseiten und Landing Pages unterstützen einen Custom Code-Block. Kajabi führt JavaScript in diesem Block aus, wenn es in `<script>`-Tags eingeschlossen ist, was das FastComments-Snippet enthält.

1. Öffnen Sie im Dashboard den Tab `Website` und öffnen Sie die Seite im Seiten-Editor. Landing Pages werden unter `Website` > `Landing Pages` aufgelistet.
2. Öffnen Sie den Abschnitt, in dem die Kommentare erscheinen sollen, und klicken Sie auf `Add block`.
3. Wählen Sie `Custom Code`.
4. Fügen Sie den folgenden Code in das Feld `Code` ein.
5. Speichern Sie die Seite.

[code-example-start config = {}; title = 'Kajabi-Seiten-Kommentare-Code'; isFunctional = false; code-example-end]

Jede Seite erhält ihren eigenen Kommentar-Thread, der durch die Seitenadresse identifiziert wird.

Fügen Sie das Snippet nicht in den Bereich `Custom Code` des Tabs `Settings` der Seite ein. Kajabi akzeptiert keine `<script>`-Tags in diesem Feld.