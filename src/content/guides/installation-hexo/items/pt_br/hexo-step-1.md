O Hexo carrega todos os arquivos JavaScript na pasta `scripts` do site durante a inicialização.

Na pasta raiz do seu site Hexo (a pasta que contém `_config.yml`), crie uma pasta chamada `scripts` se ela não existir. Dentro dela, crie um arquivo chamado `fastcomments.js`:

[inline-code-attrs-start title = 'Localização do arquivo'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Use a pasta `scripts` do site, não uma pasta dentro do tema, para que o arquivo seja mantido quando o tema for atualizado ou substituído.