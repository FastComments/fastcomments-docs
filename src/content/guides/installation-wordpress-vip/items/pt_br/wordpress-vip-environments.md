Um aplicativo WordPress VIP tem um ambiente de produção e pode ter ambientes que não são de produção. Cada novo ambiente tem um domínio de conveniência, um subdomínio de `go-vip.net` ou `go-vip.co`. Um ambiente que não é de produção pode manter seu domínio de conveniência ou usar um domínio personalizado. Um ambiente de produção deve ter um domínio personalizado para ser lançado ([Domínio de conveniência](https://docs.wpvip.com/domains/convenience-domains/)).

#### Sincronização de dados

Uma sincronização de dados copia o banco de dados completo de um ambiente para outro e substitui os domínios do ambiente de origem pelos do destino ([Sincronização de dados entre ambientes](https://docs.wpvip.com/databases/data-sync-between-environments/)). O banco de dados contém as configurações do plugin FastComments e o token que conecta o plugin à sua conta FastComments. Um ambiente sincronizado a partir da produção carrega as mesmas threads de comentários que a produção, porque o plugin identifica cada thread pelo ID do post do WordPress.

Desde a versão 3.20.0, o plugin detecta que o site está sendo executado em um endereço diferente daquele em que foi conectado. Essa detecção não é afetada pela substituição de domínio. O plugin para de sincronizar comentários e usuários nesse ambiente e exibe um aviso no admin do WordPress com três opções:

- `This is a copy`: a sincronização permanece desativada e os comentários são somente leitura neste ambiente. Use isso para ambientes que não são de produção.
- `The site moved`: a conexão é movida para este endereço e a sincronização é retomada aqui. O site no endereço antigo para de sincronizar.
- `This is a new site`: o site é desconectado do FastComments e a configuração começa novamente. Os comentários no WordPress são mantidos.

Antes de uma escolha ser feita, os comentários são somente leitura nos ambientes que não são de produção. `wp_get_environment_type()` retorna `development`, `staging` ou `local` lá, e o plugin torna os comentários somente leitura em um endereço alterado em qualquer tipo de ambiente diferente de `production`.

A escolha é armazenada no banco de dados do ambiente. A próxima sincronização de dados a partir da produção a sobrescreve, e o aviso aparece novamente.

#### Manter Ambientes que Não São de Produção Somente Leitura

Para pausar o FastComments em todos os ambientes que não são de produção sem precisar escolher após cada sincronização de dados, defina `FASTCOMMENTS_SAFE_MODE` em `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Com essa constante definida como `true`, a sincronização fica desativada, os comentários existentes são exibidos como somente leitura e o aviso não é necessário. A configuração do FastComments não pode ser concluída em um ambiente onde a constante é `true`.

#### Testar a Publicação em um Ambiente que Não É de Produção

Para testar a publicação de comentários, deixe `FASTCOMMENTS_SAFE_MODE` indefinida nesse ambiente. Se o banco de dados dele foi copiado de um ambiente de produção conectado, escolha `This is a new site`. Em seguida, execute a configuração e conecte o ambiente a uma conta FastComments separada, para que os comentários de teste não sejam adicionados às threads de comentários de produção.

#### Lançando um Site

Definir um domínio personalizado como domínio principal no VIP Dashboard substitui o domínio de conveniência no banco de dados. Se o plugin foi conectado enquanto o ambiente de produção usava seu domínio de conveniência, isso é uma mudança de endereço. Os visitantes ainda podem publicar comentários no ambiente de produção, mas a sincronização fica pausada. Escolha `The site moved` no admin do WordPress para retomá-la.