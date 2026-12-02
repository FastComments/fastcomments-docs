Hexo podczas inicjalizacji ładuje każdy plik JavaScript z folderu `scripts` witryny.

W folderze głównym witryny Hexo (folderze zawierającym `_config.yml`) utwórz folder o nazwie `scripts`, jeśli jeszcze nie istnieje. Wewnątrz niego utwórz plik o nazwie `fastcomments.js`:

[inline-code-attrs-start title = 'Lokalizacja pliku'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Użyj folderu `scripts` witryny, a nie folderu wewnątrz motywu, aby plik został zachowany przy aktualizacji lub wymianie motywu.