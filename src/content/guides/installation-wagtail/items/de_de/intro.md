Diese Anleitung fügt das FastComments Live-Kommentierungs-Widget zu einer Wagtail-Website hinzu. Der Widget-Code wird in einer Django-Vorlage platziert, die von den Seitenvorlagen eingebunden wird, sodass jede Wagtail-Seite ihren eigenen Kommentar-Thread erhält.

Die Kommentarfunktion, die mit Wagtail mitgeliefert wird, ist für Redakteure gedacht, die im Admin-Bereich arbeiten, und fügt der öffentlichen Website keine Kommentare hinzu. Siehe [Wagtail Admin Comments](#wagtail-admin-comments).

Die Installation erfordert Zugriff auf die Vorlagen des Projekts. Die optionale Einstellung pro Seite erfordert außerdem eine Änderung am Seitenmodell und eine Datenbankmigration.

Diese Anleitung erfordert ein FastComments-Konto. [Hier können Sie ein Konto erstellen.](https://fastcomments.com/auth/tenant-signup?packageId=flex)