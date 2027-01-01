Gere o site e inicie o servidor local a partir da pasta raiz do projeto:

[inline-code-attrs-start title = 'Visualizar o Site'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Abra um artigo em `http://localhost:8000/`. O widget aparece abaixo do artigo.

A opção `--autoreload` monitora o conteúdo, o arquivo de configurações e o tema. Ela não monitora as pastas em `THEME_TEMPLATES_OVERRIDES`, então reinicie o comando após editar `theme_overrides/article.html`.

#### SITEURL em Desenvolvimento e Produção

Um projeto criado com `pelican-quickstart` possui dois arquivos de configurações:

- `pelicanconf.py` é usado para o desenvolvimento local e define `SITEURL = ""`. O template então omite `url`, e o widget usa o endereço da página no navegador.
- `publishconf.py` é usado para o site publicado. Defina `SITEURL` neste arquivo com o endereço do site, incluindo `https://` e sem barra final.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` importa as configurações de `pelicanconf.py`, então `THEME_TEMPLATES_OVERRIDES` não precisa ser repetido.

Gere a versão de produção do site com `publishconf.py` e, em seguida, faça o deploy da pasta `output` com seu fluxo de trabalho habitual:

[inline-code-attrs-start title = 'Gerar o Site de Produção'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

O `urlId` de um artigo é o mesmo em ambas as versões, então os comentários postados na pré-visualização local são adicionados ao tópico do artigo publicado.