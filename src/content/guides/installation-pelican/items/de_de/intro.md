Diese Anleitung fügt das FastComments Live-Kommentar-Widget zu den Artikeln einer mit Pelican erstellten Website hinzu.

Pelican generiert statische Seiten und speichert keine Kommentare. Das Standard-Theme `notmyidea` verfügt über integrierte Unterstützung für Disqus. Wenn Ihre Website es verwendet, siehe [Disqus-Kommentare entfernen](#pelican-remove-disqus).

Die Methode in dieser Anleitung verwendet die Pelican-Einstellung `THEME_TEMPLATES_OVERRIDES`, um die Artikelvorlage des Themes über einen Ordner in Ihrem Projekt zu erweitern. Das installierte Theme wird nicht bearbeitet, sodass die Änderung bei einer Aktualisierung des Themes erhalten bleibt.

Diese Anleitung erfordert ein FastComments-Konto. [Hier können Sie ein Konto erstellen.](https://fastcomments.com/auth/tenant-signup?packageId=flex)