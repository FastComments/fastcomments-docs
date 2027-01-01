W folderze głównym projektu (folderze zawierającym `mkdocs.yml`) utwórz następujące foldery i puste pliki:

[inline-code-attrs-start title = 'Lokalizacje plików'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Dodaj następujące ustawienia do `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Scal te ustawienia z tymi, które już znajdują się w pliku. Jeśli `custom_dir` jest już ustawiony, użyj istniejącego folderu zamiast `overrides`.

- `site_url` to adres, pod którym publikowana jest witryna. MkDocs używa go do generowania pełnego adresu URL każdej strony, a FastComments wykorzystuje go do linków w e-mailach powiadomień i na stronie moderacji. Błyskawiczne ładowanie (`navigation.instant`) również tego wymaga.
- `custom_dir` to folder zawierający nadpisania szablonów. Pliki w nim zastępują pliki motywu o tej samej ścieżce.
- Ścieżki w `extra_javascript` są względne względem folderu `docs`.