Ten przewodnik dodaje widżet komentarzy na żywo FastComments do artykułów witryny zbudowanej z użyciem Pelican.

Pelican generuje statyczne strony i nie przechowuje komentarzy. Jego domyślny motyw, `notmyidea`, ma wbudowane wsparcie dla Disqus. Jeśli Twoja witryna z niego korzysta, zobacz [Usuwanie komentarzy Disqus](#pelican-remove-disqus).

Metoda opisana w tym przewodniku wykorzystuje ustawienie Pelican `THEME_TEMPLATES_OVERRIDES`, aby rozszerzyć szablon artykułów motywu z folderu w Twoim projekcie. Zainstalowany motyw nie jest edytowany, więc zmiana zostaje zachowana przy aktualizacji motywu.

Ten przewodnik wymaga konta FastComments. [Konto możesz utworzyć tutaj.](https://fastcomments.com/auth/tenant-signup?packageId=flex)