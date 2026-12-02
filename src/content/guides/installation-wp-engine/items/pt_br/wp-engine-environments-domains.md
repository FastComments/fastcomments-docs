O widget do FastComments carrega apenas em domínios listados na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta. Adicione todos os domínios em que o site é aberto.

#### Domínios de Ambientes

Um site WP Engine pode ter ambientes de Produção, Staging e Development. Cada ambiente tem um domínio padrão no formato `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Adicione o seguinte na página de configuração de domínios:

- Os domínios personalizados do ambiente de produção, como `example.com` e `www.example.com`.
- O domínio `environmentname.wpenginepowered.com` de cada ambiente de staging ou development em que o plugin estiver ativo.
- O domínio `environmentname.wpenginepowered.com` de produção, se o site for aberto nesse domínio antes de um domínio personalizado ser apontado para ele.

#### Cópia de Ambientes

Uma cópia feita com `Push to` ou `Pull from` no User Portal inclui o banco de dados quando você escolhe `Full`, ou `Custom` com as tabelas do banco de dados selecionadas ([Copy an Environment](https://wpengine.com/support/copy-site/)). O banco de dados contém as configurações do plugin FastComments, então um ambiente de staging copiado da produção usa a mesma conta do FastComments e carrega as mesmas threads de comentários que a produção, porque o plugin identifica cada thread pelo ID do post do WordPress. Comentários publicados no staging aparecem no site de produção. Remova os comentários de teste da página de moderação do FastComments após os testes.

O banco de dados copiado também contém o token que conecta o plugin ao FastComments, então a cópia executa sua própria sincronização de comentários com a mesma conta. Desative o plugin nos ambientes de staging e development quando não estiverem sendo testados. Desativá-lo remove o token do banco de dados desse ambiente e interrompe a sincronização nele. Isso não altera o site de produção.

As configurações do WP Engine, como exclusões de cache, não são copiadas entre ambientes. Verifique a opção `Alternate cron` em cada ambiente separadamente.