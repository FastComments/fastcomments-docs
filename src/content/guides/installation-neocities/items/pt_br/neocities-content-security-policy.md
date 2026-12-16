O Neocities envia um cabeçalho `Content-Security-Policy` com todas as páginas. Esse cabeçalho limita quais recursos externos uma página pode carregar e com quais pode se comunicar.

Até 31 de outubro de 2026, a política para contas gratuitas bloqueava scripts de solicitar dados de outros sites e impedia que formulários enviassem dados para outros sites. Widgets de comentários que dependiam de qualquer um desses recursos não funcionavam em contas gratuitas.

A partir dessa data, as contas gratuitas passaram a usar uma política mais flexível:

[inline-code-attrs-start title = 'Content-Security-Policy do Neocities para Contas Gratuitas'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

O código do FastComments carrega um script de `cdn.fastcomments.com` e renderiza a seção de comentários em um iframe servido de `fastcomments.com`. Essa política permite ambos. Não é necessário o plano Supporter nem nenhuma alteração no site.

Se a seção de comentários não aparecer, abra o console de desenvolvedor do navegador na página e verifique se há mensagens que mencionem `Content-Security-Policy`.