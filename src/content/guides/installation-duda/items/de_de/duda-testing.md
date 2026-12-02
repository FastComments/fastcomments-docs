Dudas Richtlinien für benutzerdefinierten Code empfehlen, vor dem Hinzufügen von benutzerdefiniertem Code ein Backup der Website zu erstellen und den Code zuerst auf einer separaten Testseite zu testen.

Dudas Vorschau läuft über HTTPS. Der FastComments-Code lädt sein Skript über HTTPS, daher ist er mit der Vorschau und dem Editor kompatibel.

Um eine Seite außerhalb des Editor-Iframes in der Vorschau anzuzeigen, ändern Sie den Editor-Link in das folgende Format, wobei `xxxxx` die Website-Kennung aus Ihrem Editor-Link ist:

[inline-code-attrs-start title = 'Duda Vorschau-URL'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Kommentar-Threads werden anhand der Seiten-URL identifiziert. Ein Thread, der über eine Vorschau-URL erstellt wurde, ist getrennt vom Thread auf der veröffentlichten Seite. Prüfen Sie daher das Endergebnis auf der veröffentlichten Website.

Der Duda-Support behebt keine Probleme mit benutzerdefiniertem Code. Bei Problemen mit dem Kommentar-Widget wenden Sie sich an den FastComments-Support.