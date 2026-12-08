- Joomla 4.4 oder höher, einschließlich Joomla 5 und 6
- PHP 7.4 oder höher auf Joomla 4.4, und PHP 8.1 oder höher auf Joomla 5 und 6, wie Joomla selbst es erfordert
- Ein [FastComments](https://fastcomments.com)-Konto. Sicheres SSO, Seitensynchronisierung und Autoren-E-Mails erfordern ebenfalls Ihr API-Geheimnis.

Für Joomla 3.9 und 3.10 verwenden Sie stattdessen das [Joomla-3-Paket](#joomla-3-and-k2).

Die Erweiterung hängt nur vom Joomla-Kern ab. Skripte werden über Joomlas Web Asset Manager geladen, ohne Inline-Skripte, sodass das Widget unter einer strengen Content Security Policy funktioniert.

Ein `<noscript>`-Fallback zeigt Besuchern und Crawlern ohne JavaScript serverseitig gerenderte Kommentare an.