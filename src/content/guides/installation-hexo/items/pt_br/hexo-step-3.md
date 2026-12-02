Os scripts são carregados quando o Hexo é iniciado. Se `hexo server` já estiver em execução, pare-o e inicie-o novamente para que ele carregue `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Iniciar o Servidor Local'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Abra um post em `http://localhost:4000/` para verificar se o widget de comentários aparece abaixo do conteúdo do post.

Quando o widget aparecer como esperado, gere e faça o deploy do site com seu fluxo de trabalho habitual, por exemplo:

[inline-code-attrs-start title = 'Gerar e Fazer Deploy'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` remove o arquivo de cache e os arquivos gerados anteriormente, para que todos os posts sejam regenerados com o novo script.