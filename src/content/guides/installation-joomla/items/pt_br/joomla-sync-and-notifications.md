A aba **Sync and Notifications** do plugin mantém o FastComments atualizado com seus artigos e envia e-mails aos autores sobre novos comentários. Ambos os recursos precisam do API Secret.

<div class="screenshot white-bg">
    <div class="title">Configurações de Sync and Notifications</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Configurações de Sync and Notifications" />
</div>

## Sincronização de páginas

Com **Sync Pages** ativado (o padrão), salvar um artigo atualiza seu título e URL no FastComments, de modo que o painel de moderação e os módulos Recent Discussions e Top Pages exibam o título atual. Excluir um artigo, esvaziando-o da lixeira, exclui seus comentários no FastComments. Uma thread que outro artigo ainda usa por meio de um Thread Identifier não é excluída.

## E-mails para autores

Com **Email Authors** ativado, o plugin envia um e-mail ao autor de um artigo quando um novo comentário no artigo é aprovado. Ele usa as configurações de e-mail do Joomla. O plugin recebe comentários por meio de um webhook do FastComments:

1. Na sua conta FastComments, vá para [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Adicione um webhook para comentários novos e atualizados com esta URL, substituindo `example.com` pelo endereço do seu site:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

O plugin verifica a assinatura HMAC de cada requisição com seu API Secret e rejeita requisições não assinadas com HTTP 403.

Cada comentário envia no máximo um e-mail. Um comentário retido para moderação envia seu e-mail quando é aprovado, se isso acontecer dentro de um dia após a publicação. Spam e comentários do próprio autor do artigo não geram e-mail.