No painel administrativo do WordPress, vá para `Plugins > Add Plugin`, pesquise por `FastComments`, clique em `Install Now` e depois em `Activate`. O plugin também pode ser baixado em [wordpress.org](https://wordpress.org/plugins/fastcomments/) e enviado com `Plugins > Add Plugin > Upload Plugin`.

Após a ativação, clique em `FastComments` no menu administrativo. A configuração pergunta se sua conta está na UE, conecta o site a uma conta FastComments e pode enviar os comentários existentes do WordPress do site. Mantenha a página de configuração aberta até que o envio seja concluído. Cada etapa da configuração, bem como moderação, notificações e SSO, está descrita no [guia do WordPress](/guide-installation-wordpress.html).

#### Políticas de Plugins do WP Engine

O FastComments não está na [lista de plugins não permitidos](https://wpengine.com/support/disallowed-plugins/) do WP Engine. O WP Engine afirma que essa lista é a única fonte oficial de plugins não permitidos.

#### Requisitos de Rede

Toda a comunicação entre o plugin e o FastComments é feita via HTTPS de saída, do servidor WordPress para `fastcomments.com`, ou `eu.fastcomments.com` para contas da UE. Os comentários são sincronizados de volta para o WordPress pelo servidor WordPress consultando o FastComments, portanto o FastComments não abre conexões de entrada para o site.

A página de configuração do plugin chama rotas da API REST exclusivas de administradores no site em `/wp-json/fastcomments/v1/api/`, solicitadas como `/index.php?rest_route=/fastcomments/v1/api/...`. Essas rotas aceitam apenas solicitações de administradores conectados.