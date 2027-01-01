Das Theme `notmyidea` zeigt einen Disqus-Kommentarbereich auf Artikeln an, wenn sowohl `DISQUS_SITENAME` als auch `SITEURL` gesetzt sind. Da `SITEURL` während der Entwicklung normalerweise leer ist, kann der Disqus-Bereich in der lokalen Vorschau fehlen und auf der veröffentlichten Website vorhanden sein.

Um nur FastComments anzuzeigen, entfernen Sie die Zeile `DISQUS_SITENAME` sowohl aus `pelicanconf.py` als auch aus `publishconf.py` und generieren Sie die Website erneut. Dies entfernt auch das Disqus-Kommentaranzeige-Skript des Themes und die Kommentar-Links in den Artikellisten.

Das Theme `simple` enthält keinen Kommentarbereich.

Andere Themes können eigene Kommentar-Einstellungen haben. Schlagen Sie die Namen in der Dokumentation des jeweiligen Themes nach und deaktivieren Sie sie, damit Artikel nicht zwei Kommentarbereiche anzeigen.