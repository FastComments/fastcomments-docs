Softr Classic-Apps haben einen Single-Page-Application-Modus (SPA) unter `Settings`, `Advanced`. Er ist standardmäßig deaktiviert. Wenn er aktiviert ist, wechselt die App zwischen Seiten, ohne die gesamte Seite neu zu laden.

Im SPA-Modus wird Code im App-Level-Header und -Footer nur einmal ausgeführt, beim ersten Laden der Seite. Behalten Sie den FastComments-Code im Custom Code Block jeder Seite und verschieben Sie ihn nicht in die App-Level-Einstellungen für benutzerdefinierten Code.

Das FastComments-Skript entfernt das Widget, wenn sein Element von der Seite entfernt wird, daher benötigen die Snippets in dieser Anleitung keinen Aufräumcode.