O Document360 tem uma configuração opcional de Content Security Policy (CSP) que limita quais recursos externos o site da base de conhecimento pode carregar. Se estiver habilitada, adicione os domínios do FastComments à política. Se não estiver habilitada, nenhuma alteração é necessária.

1. No portal da base de conhecimento, vá para `Settings` > `Knowledge base site` > `Security`.
2. Adicione `https://cdn.fastcomments.com` ao campo `Script source`.
3. Adicione `https://fastcomments.com` ao campo `Frame source`.
4. Clique em `Save`.

Separe vários domínios em um campo com vírgulas.

Para contas do FastComments na região da UE, use `https://cdn-eu.fastcomments.com` e `https://eu.fastcomments.com` em vez disso.

Se o widget não aparecer, abra o console de desenvolvedor do navegador em uma página de artigo e verifique se há mensagens que mencionem `Content-Security-Policy`.