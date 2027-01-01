Na pasta raiz do seu projeto (a pasta que contém `mkdocs.yml`), crie as seguintes pastas e arquivos vazios:

[inline-code-attrs-start title = 'Localização dos arquivos'; type = 'text'; isFunctional = false; inline-code-attrs-end]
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

Adicione as seguintes configurações ao `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Mescle essas configurações com as que já existem no arquivo. Se `custom_dir` já estiver definido, use a pasta existente em vez de `overrides`.

- `site_url` é o endereço onde o site é publicado. O MkDocs o usa para gerar a URL completa de cada página, que o FastComments usa para links nos e-mails de notificação e na página de moderação. O carregamento instantâneo (`navigation.instant`) também exige essa configuração.
- `custom_dir` é a pasta que contém as sobrescritas de template. Os arquivos nela substituem os arquivos do tema com o mesmo caminho.
- Os caminhos em `extra_javascript` são relativos à pasta `docs`.