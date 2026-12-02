No Pantheon, o código só pode ser adicionado ou alterado no ambiente Dev (e em ambientes Multidev). Test e Live recebem código por meio de deploys, e seu código é somente leitura. A instalação de um plugin pelo painel do WordPress funciona apenas no Dev, no modo de conexão SFTP. Se o WordPress solicitar credenciais de FTP, o ambiente ou o modo de conexão está errado.

#### Instalar no Dev

1. No Site Dashboard do Pantheon, abra a aba `Dev`, selecione `Code` e defina o modo de conexão como `SFTP`.
2. Clique em `Site Admin` para abrir o painel do WordPress do Dev.
3. Vá para `Plugins > Add New`, pesquise por `FastComments` e clique em `Install Now`.
4. Volte ao Site Dashboard, revise as alterações pendentes, insira uma mensagem de commit e clique em `Commit`.

O plugin também está disponível em [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Sites baseados no upstream `wordpress-composer-managed` do Pantheon adicionam plugins com o Composer, a partir do mirror do WordPress.org configurado no `composer.json` do site (WPackagist ou WP Packages).

#### Fazer deploy para Test e Live

1. Abra a aba `Test`, selecione `Deploys` e clique em `Deploy Code from Development to Test Environment`.
2. Abra a aba `Live`, selecione `Deploys` e clique em `Deploy Code from Test to Live Environment`.

A ativação do plugin é armazenada no banco de dados, e cada ambiente tem seu próprio banco de dados. Ative o plugin em cada ambiente onde deseja usar o FastComments, a partir de `Plugins` no painel do WordPress desse ambiente.

Os mesmos passos com o Terminus:

[inline-code-attrs-start title = 'Instalar e fazer deploy com o Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Executar a configuração no Live

Clique em `FastComments` na navegação lateral do WordPress do site Live e siga os passos de configuração. O banco de dados do Live contém os comentários atuais do site, portanto execute a configuração lá para enviá-los ao FastComments. A configuração é descrita no [guia do WordPress](/guide-installation-wordpress.html).

#### Requisitos de rede

Todas as requisições feitas pelo plugin são requisições HTTPS de saída do Pantheon para `fastcomments.com`, ou para `eu.fastcomments.com` no caso de contas da UE. As rotas REST do plugin em `/wp-json/fastcomments/v1/api/` são usadas pelas páginas de administração do plugin e exigem um administrador.