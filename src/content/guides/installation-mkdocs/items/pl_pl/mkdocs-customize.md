Opcje stylizacji i konfiguracji widżetu są opisane w [dokumentacji dostosowywania](/guide-customizations-and-configuration.html).

W motywie Material for MkDocs opcje konfiguracji dodaje się do obiektu `config` w pliku `docs/javascripts/fastcomments.js`. W motywach `mkdocs` i `readthedocs` dodaje się je do obiektu przekazywanego do `window.FastCommentsUI` w pliku `overrides/main.html`.

Po zmianie któregokolwiek z tych plików zbuduj i wdróż stronę ponownie.