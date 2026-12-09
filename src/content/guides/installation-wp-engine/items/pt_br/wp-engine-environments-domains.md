O widget do FastComments carrega apenas nos domínios listados na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta. Adicione todos os domínios em que o site é aberto.

#### Domínios de ambiente

Um site WP Engine pode ter ambientes de Produção, Staging e Development. Cada ambiente tem um domínio padrão no formato `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Adicione o seguinte na página de configuração de domínios:

- Os domínios personalizados do ambiente de produção, como `example.com` e `www.example.com`.
- O domínio `environmentname.wpenginepowered.com` de cada ambiente de staging ou development em que o plugin estiver ativo.
- O domínio `environmentname.wpenginepowered.com` de produção, se o site for aberto nesse domínio antes de um domínio personalizado ser apontado para ele.

#### Cópia de ambientes

Uma cópia feita com `Push to` ou `Pull from` no User Portal inclui o banco de dados quando você escolhe `Full`, ou `Custom` com as tabelas do banco de dados selecionadas ([Copy an Environment](https://wpengine.com/support/copy-site/)). O banco de dados contém as configurações do plugin FastComments e o token que conecta o plugin à sua conta FastComments. Um ambiente de staging copiado da produção carrega as mesmas threads de comentários que a produção, porque o plugin identifica cada thread pelo ID do post do WordPress.

A partir da versão 3.20.0, o plugin detecta que o site está sendo executado em um endereço diferente daquele em que foi conectado. Ele interrompe a sincronização de comentários e usuários nesse ambiente e exibe um aviso no admin do WordPress com três opções:

- `This is a copy`: a sincronização permanece desativada e os comentários ficam somente leitura neste ambiente. Use isso para ambientes de staging e development.
- `The site moved`: a conexão é movida para este endereço e a sincronização é retomada aqui. O site no endereço antigo para de sincronizar.
- `This is a new site`: o site é desconectado do FastComments e a configuração começa novamente. Os comentários no WordPress são mantidos.

Até que um administrador escolha, os visitantes da cópia ainda podem postar comentários, e esses comentários aparecem no site de produção. A exceção é um ambiente em que o WordPress reporta um tipo de ambiente diferente de `production`. Os comentários ficam somente leitura nesse ambiente antes de uma escolha ser feita. Escolha `This is a copy` após copiar a produção para um ambiente pela primeira vez.

Alterar o endereço do WordPress do ambiente de produção do domínio `environmentname.wpenginepowered.com` para um domínio personalizado depois que o plugin foi conectado também é uma mudança de endereço. Os comentários continuam funcionando no ambiente de produção nesse meio tempo. Escolha `The site moved` para retomar a sincronização.

Para manter um ambiente pausado independentemente do seu endereço, adicione `define('FASTCOMMENTS_SAFE_MODE', true);` ao seu `wp-config.php`. A sincronização permanece desativada e os comentários ficam somente leitura até que a linha seja removida.

Configurações do WP Engine, como exclusões de cache, não são copiadas entre ambientes. Verifique a opção `Alternate cron` em cada ambiente separadamente.