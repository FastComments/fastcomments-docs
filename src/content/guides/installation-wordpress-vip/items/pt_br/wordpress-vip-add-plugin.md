No WordPress VIP, plugins não podem ser instalados, atualizados ou excluídos pelo painel administrativo do WordPress. Eles são adicionados fazendo commit de seus arquivos no diretório `/plugins` do repositório wpcomvip da aplicação ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). O WordPress VIP solicita um pull request separado para cada plugin.

Cada ambiente faz deploy a partir de um branch do repositório. O branch é exibido no VIP Dashboard em `Code > Repository Management` para o ambiente selecionado. Nos comandos a seguir, substitua `<repository>` pelo nome do repositório e `<non-production-branch>` pelo branch que faz deploy para um ambiente de não-produção:

[inline-code-attrs-start title = 'Adicionar o Plugin FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

O arquivo compactado é a versão atual de [wordpress.org](https://wordpress.org/plugins/fastcomments/). Ele é descompactado em `plugins/fastcomments`, e o arquivo principal do plugin é `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Abra um pull request de `add/fastcomments` contra o branch de não-produção. Ao mesclá-lo, o código é implantado nesse ambiente. Após os testes, abra um segundo pull request de `add/fastcomments` contra o branch que faz deploy para produção.

Estas etapas se aplicam a ambientes que usam Default Deployment. Um ambiente que usa Custom Deployment implanta o código a partir de outro repositório. Nesse caso, adicione o plugin ao diretório `/plugins` desse repositório.

#### Sistema de arquivos

Os contêineres de aplicação no WordPress VIP são somente leitura, e plugins que gravam arquivos no sistema de arquivos local não funcionam sem alterações ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). O plugin FastComments não grava arquivos. Ele armazena suas configurações como opções do WordPress e seu estado de sincronização em duas tabelas do banco de dados, `fastcomments_comment_ids` e `fastcomments_event_ids`, com o prefixo de tabelas do site.

#### Requisições de saída

Toda a comunicação entre o plugin e o FastComments é feita por HTTPS de saída, do servidor WordPress para `fastcomments.com`, ou `eu.fastcomments.com` para contas da UE, através da WordPress HTTP API. O FastComments não abre conexões de entrada para o site.

O plugin envia essas requisições durante a configuração, quando a sincronização é executada, quando um administrador usa as configurações de sincronização e SSO do plugin e, com o SSO habilitado, quando um usuário do WordPress é criado ou alterado. Ele não envia requisições ao FastComments durante a renderização de um post. O navegador do visitante carrega os comentários.