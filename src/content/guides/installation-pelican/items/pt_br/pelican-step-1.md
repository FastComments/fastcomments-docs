Na pasta raiz do seu projeto (a pasta que contém `pelicanconf.py`), crie uma pasta chamada `theme_overrides`. Dentro dela, crie um arquivo chamado `article.html`:

[inline-code-attrs-start title = 'Localização dos arquivos'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Adicione a pasta ao `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

O valor deve ser uma lista. O Pelican pesquisa as pastas listadas em busca de templates antes de pesquisar a pasta `templates` do tema.

Um caminho relativo é resolvido a partir da pasta na qual o comando `pelican` é executado, então execute o comando a partir da pasta raiz do projeto.