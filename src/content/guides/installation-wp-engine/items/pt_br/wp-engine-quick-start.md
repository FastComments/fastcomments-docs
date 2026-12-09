1. No admin do WordPress do ambiente WP Engine, vá para `Plugins > Add Plugin`, pesquise por `FastComments`, depois instale e ative o plugin.
2. Clique em `FastComments` no menu do admin e conclua a configuração.
3. Adicione o domínio do site, e o domínio `environmentname.wpenginepowered.com` de qualquer ambiente em que você faça testes, na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains).
4. Limpe o cache da página em `WP Engine > Caching > Clear All Caches` no admin do WordPress para que as páginas em cache carreguem o widget.
5. Escolha como os comentários são aprovados e como o spam é tratado na página [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings).
6. Adicione as pessoas que revisam os comentários na página [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators).
7. No User Portal do WP Engine, ative `Alternate cron` na página `Utilities` do ambiente para que a sincronização de comentários seja executada conforme o agendamento.