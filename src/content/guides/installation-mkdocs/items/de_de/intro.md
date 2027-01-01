Diese Anleitung fügt das FastComments Live-Kommentierungs-Widget zu einer Dokumentationsseite hinzu, die mit MkDocs erstellt wurde.

MkDocs enthält kein Kommentar-System. Das Widget wird über die Einstellung `theme.custom_dir` hinzugefügt, die einzelne Theme-Templates aus einem Ordner in Ihrem Projekt überschreibt. Das installierte Theme wird nicht bearbeitet.

Die Anweisungen hängen vom in `mkdocs.yml` festgelegten Theme ab:

- Für Material for MkDocs (`name: material`) beginnen Sie mit [Schritt 1: Konfiguration des Overrides-Ordners](#mkdocs-material-step-1).
- Für die in MkDocs enthaltenen Themes (`name: mkdocs` und `name: readthedocs`) siehe [Kommentare zu den mkdocs- und readthedocs-Themes hinzufügen](#mkdocs-built-in-themes).

Die Maintainer von Material for MkDocs haben angekündigt, dass das Theme am 5. Mai 2027 das Ende seines Lebenszyklus erreicht ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Die Schritte in dieser Anleitung gelten für Version 9.

Diese Anleitung erfordert ein FastComments-Konto. [Hier können Sie ein Konto erstellen.](https://fastcomments.com/auth/tenant-signup?packageId=flex)