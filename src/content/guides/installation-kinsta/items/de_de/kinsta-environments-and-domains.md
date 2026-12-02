#### Kinsta-Domains

FastComments wird nur auf Domains geladen, die auf der [Domain-Konfigurationsseite](https://fastcomments.com/auth/my-account/configure-domains) Ihres Kontos aufgeführt sind. Fügen Sie jede Domain hinzu, über die die Website ausgeliefert wird:

- Die benutzerdefinierte Domain der Website, z. B. `example.com`.
- Die temporäre Domain `sitename.kinsta.cloud`, falls Besucher oder Tester sie verwenden. Sie ist in MyKinsta auf der Seite `Domains` der Website aufgeführt.
- Domains von Staging-Umgebungen, falls Sie FastComments auf Staging testen. Standard-Staging-Umgebungen verwenden `stg-sitename-environmentname.kinsta.cloud` und Premium-Staging-Umgebungen verwenden `env-sitename-environmentname.kinsta.cloud`. Ältere Staging-Umgebungen verwenden möglicherweise `staging-sitename.kinsta.cloud`.

#### Staging-Umgebungen

Eine Kinsta-Staging-Umgebung ist eine Kopie der Live-Website. Der Full-Page-Cache von Kinsta ist auf Staging standardmäßig deaktiviert, und Server-Cron-Jobs der Live-Umgebung sind auf Staging nicht aktiv ([Kinsta Docs: Staging Environments](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Wenn eine Staging-Umgebung von einer Live-Website erstellt wird, auf der FastComments bereits läuft, enthält die kopierte Datenbank die Einstellungen des Plugins und das Token, das es mit Ihrem FastComments-Konto verbindet.

Das Plugin identifiziert den Kommentar-Thread eines Beitrags anhand seiner Post-ID, nicht anhand der Domain. Ein Beitrag auf einer Staging-Kopie der Website zeigt denselben Kommentar-Thread wie der Beitrag auf Live, und auf Staging gepostete Kommentare erscheinen auf Live. Löschen Sie Testkommentare im FastComments-Moderations-Dashboard.

Das kopierte Token ermöglicht es der Staging-Website, ihre eigene Kommentar-Synchronisation mit demselben Konto auszuführen. Deaktivieren Sie das Plugin auf Staging, wenn es nicht getestet wird. Durch die Deaktivierung wird das Token aus der Staging-Datenbank entfernt und die Synchronisation dort gestoppt. Die Live-Website wird dadurch nicht verändert.

#### Übertragen von Staging auf Live

Kinsta kann Dateien, die Datenbank oder beides von Staging auf Live übertragen. Das Übertragen der Datenbank ersetzt die Live-Datenbank, und Kommentare sowie andere Änderungen, die auf der Live-Website seit der Erstellung der Staging-Umgebung vorgenommen wurden, gehen verloren.

Um das FastComments-Plugin von Staging auf Live zu übertragen, übertragen Sie nur `Files`, aktivieren Sie dann das Plugin und führen Sie das FastComments-Setup auf der Live-Website aus. Beim Ausführen des Setups auf Live werden die aktuellen Kommentare der Live-Website hochgeladen.