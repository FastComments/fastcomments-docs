1. No admin do WordPress do ambiente WP Engine, vá para `Plugins > Add Plugin`, pesquise por `FastComments`, depois instale e ative o plugin.
2. Clique em `FastComments` no menu do admin e conclua a configuração.
3. Adicione o domínio do site, e o domínio `environmentname.wpenginepowered.com` de qualquer ambiente em que você faça testes, na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains).
4. Limpe o cache da página em `WP Engine > Caching > Clear All Caches` no admin do WordPress para que as páginas em cache carreguem o widget.
5. No WP Engine User Portal, ative `Alternate cron` na página `Utilities` do ambiente para que a sincronização de comentários seja executada conforme o agendamento.