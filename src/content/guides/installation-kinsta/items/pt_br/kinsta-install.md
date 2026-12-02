Os sites Kinsta usam o instalador padrão de plugins do WordPress. O MyKinsta pode atualizar, ativar e desativar plugins já instalados, mas novos plugins são instalados pelo WordPress.

#### Instalar pelo WordPress

1. Faça login no painel do WordPress do site.
2. Vá para `Plugins > Add New` e pesquise por `FastComments`.
3. Clique em `Install Now` e depois em `Activate`.

O plugin também pode ser baixado em [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) e enviado com `Plugins > Add New > Upload Plugin`.

O FastComments não está na [lista de plugins banidos e incompatíveis](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) da Kinsta, então a Kinsta não bloqueia a instalação.

#### Executar a Configuração

Clique em `FastComments` na navegação lateral do WordPress e siga as etapas de configuração. A configuração cria ou conecta sua conta FastComments, pergunta se a conta é hospedada na UE e pode enviar os comentários existentes do WordPress. As etapas são descritas no [guia do WordPress](/guide-installation-wordpress.html).

Execute a configuração no ambiente de produção, que contém os comentários atuais do site. Consulte `Staging Environments and Domains` antes de testar em um ambiente de staging da Kinsta.

#### Requisitos de Rede

Todas as requisições feitas pelo plugin são requisições HTTPS de saída do servidor Kinsta para `fastcomments.com`, ou para `eu.fastcomments.com` para contas da UE. As rotas REST do plugin em `/wp-json/fastcomments/v1/api/` são usadas pelas páginas de administração do plugin e exigem um administrador. Não são necessárias regras de firewall de entrada nem alterações na configuração da Kinsta.