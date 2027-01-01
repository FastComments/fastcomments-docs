Der Code setzt `urlId`, das den Kommentar-Thread identifiziert, auf den Pfad des Artikels. Zum Beispiel hat der Artikel unter `https://docs.example.com/docs/set-up-billing` die `urlId` `/docs/set-up-billing`. Query-Parameter, der URL-Hash und die Domain sind nicht Teil des Wertes.

- Das Ändern des Slugs eines Artikels ändert seinen Pfad, und der Artikel zeigt dann einen neuen, leeren Thread. Eine Weiterleitungsregel in Document360 verschiebt die Kommentare nicht. Wenn nur der Titel geändert wird, ändert sich der Slug nicht.
- Ein Artikel in der Standardsprache kann sowohl mit als auch ohne Sprachcode in seiner URL verfügbar sein, z. B. `/docs/en/set-up-billing` und `/docs/set-up-billing`. Der Code entfernt den Standardsprachcode aus dem Pfad, sodass beide URLs denselben Thread anzeigen.
- Übersetzungen in anderen Sprachen behalten ihren Sprachcode im Pfad, sodass jede Übersetzung einen eigenen Thread hat.

Das Ändern von `DEFAULT_LANGUAGE`, nachdem Kommentare hinterlassen wurden, ändert die `urlId` einiger Artikel, die dann einen anderen Thread anzeigen.

Weitere Informationen finden Sie in der [urlId-Dokumentation](/guide-customizations-and-configuration.html#url-id).