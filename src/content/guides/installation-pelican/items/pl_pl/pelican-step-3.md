Wygeneruj stronę i uruchom lokalny serwer z folderu głównego projektu:

[inline-code-attrs-start title = 'Podgląd strony'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Otwórz artykuł pod adresem `http://localhost:8000/`. Widget pojawi się pod artykułem.

Opcja `--autoreload` obserwuje zawartość, plik ustawień oraz motyw. Nie obserwuje folderów w `THEME_TEMPLATES_OVERRIDES`, więc po edycji `theme_overrides/article.html` uruchom polecenie ponownie.

#### SITEURL w środowisku deweloperskim i produkcyjnym

Projekt utworzony za pomocą `pelican-quickstart` ma dwa pliki ustawień:

- `pelicanconf.py` jest używany do lokalnego rozwoju i ustawia `SITEURL = ""`. Szablon pomija wtedy `url`, a widget używa adresu strony w przeglądarce.
- `publishconf.py` jest używany dla opublikowanej strony. Ustaw `SITEURL` w tym pliku na adres witryny, z `https://` i bez ukośnika na końcu.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` importuje ustawienia z `pelicanconf.py`, więc `THEME_TEMPLATES_OVERRIDES` nie trzeba powtarzać.

Wygeneruj produkcyjną wersję strony za pomocą `publishconf.py`, a następnie wdróż folder `output` swoim zwykłym workflow:

[inline-code-attrs-start title = 'Generowanie strony produkcyjnej'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

`urlId` artykułu jest taki sam w obu wersjach, więc komentarze dodane w lokalnym podglądzie trafiają do wątku opublikowanego artykułu.