W folderze głównym projektu (folderze zawierającym `pelicanconf.py`) utwórz folder o nazwie `theme_overrides`. Wewnątrz niego utwórz plik o nazwie `article.html`:

[inline-code-attrs-start title = 'Lokalizacje plików'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Dodaj folder do `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Wartość musi być listą. Pelican przeszukuje wskazane foldery w poszukiwaniu szablonów przed przeszukaniem folderu `templates` motywu.

Ścieżka względna jest rozwiązywana względem folderu, w którym uruchamiane jest polecenie `pelican`, więc uruchamiaj polecenie z folderu głównego projektu.