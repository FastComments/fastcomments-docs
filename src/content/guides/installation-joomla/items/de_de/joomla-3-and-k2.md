Websites, die noch Joomla 3.9 oder 3.10 einsetzen, verwenden ein separates Paket, FastComments für Joomla 3. Es bietet dieselben Funktionen, Einstellungen und Thread-Identifikatoren wie das Paket für Joomla 4.4 und später, und ersetzt auch K2s eigene Kommentare auf K2-Elementen.

Es benötigt Joomla 3.9 oder 3.10 und PHP 5.6 oder später. K2 ist optional.

## Installation des Joomla-3-Pakets

1. Laden Sie `pkg_fastcomments-joomla3-<version>.zip` aus der [neuesten Joomla-3-Veröffentlichung](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest) herunter.
2. Gehen Sie in der Joomla-Verwaltung zu `Extensions > Manage > Install` und laden Sie die ZIP-Datei hoch.
3. Folgen Sie dem Link in der Bestätigungsmeldung zu den Einstellungen von **Content - FastComments**, geben Sie Ihre Tenant ID ein und speichern Sie.

Das Paket installiert das Plugin **Content - FastComments**, ein Plugin **K2 - FastComments** und dieselben vier Module. Beide Plugins sind bei der Installation aktiviert. Neue Versionen erscheinen unter `Extensions > Manage > Update`.

## K2-Elemente

Wenn K2 installiert ist, zeigt FastComments anstelle von K2s eigenen Kommentaren auf jedem K2-Element, und Kommentarzahlen erscheinen in K2-Listen. Das K2-Plugin verwendet die Einstellungen von **Content - FastComments** und folgt K2s eigenen **Comments**-Optionen für jede Kategorie und jedes Element: Ein Element mit deaktivierten Kommentaren erhält weder Widget noch Anzahl. Seitensynchronisation und Autoren-E-Mails funktionieren für K2-Elemente wie für Artikel.

Der Tab **K2** von **Content - FastComments** legt den Thread-Identifikator jedes Elements fest. **Item ID**, der Standard, benennt den Thread nach der reinen K2-Element-ID, z. B. `9263`. Die Disqus- und JComments-K2-Plugins verwenden denselben Identifikator. **k2-item-ID** benennt ihn stattdessen `k2-item-9263`.

## K2-Kommentare von Disqus migrieren

Wenn Ihre K2-Elemente das Disqus-Plugin verwendet haben, lassen Sie **K2 Thread Identifier** auf **Item ID**. Importieren Sie dann Ihren Disqus-Export unter [Import](https://fastcomments.com/auth/my-account/manage-data/import) in Ihrem FastComments-Konto und aktivieren Sie **Use Disqus Identifiers instead of page URLs**. Jedes K2-Element zeigt dann seine alten Disqus-Kommentare.

## Upgrade auf Joomla 4.4 oder später

Das Joomla-3-Paket funktioniert auch nach dem Upgrade des Website-Kerns auf Joomla 4.4 weiter, und Joomla bietet dann das Paket für Joomla 4.4 und später unter `System > Update > Extensions` an. Sie können es auch [herunterladen](https://github.com/FastComments/fastcomments-joomla/releases/latest) und über das Joomla-3-Paket installieren. Es behält die Plugin-Einstellungen, und Artikel behalten ihre Thread-Identifikatoren und Kommentare.

<sup>Hinweis!</sup> K2 läuft nur unter Joomla 3, daher benötigen K2-Elemente vor dem Upgrade ein neues Zuhause, z. B. Joomla-Artikel. Um die Kommentare eines Elements nach dem Verschieben zu behalten, setzen Sie den **Thread Identifier** des neuen Artikels auf den alten Identifikator des Elements.

Der Quellcode und die Veröffentlichungen befinden sich unter [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).