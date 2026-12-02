No painel administrativo do WordPress, vá para `Plugins > Add Plugin`, pesquise por `FastComments`, clique em `Install Now` e depois em `Activate`. O plugin também pode ser baixado de [wordpress.org](https://wordpress.org/plugins/fastcomments/) e enviado com `Plugins > Add Plugin > Upload Plugin`.

Após a ativação, clique em `FastComments` no menu administrativo. A configuração pergunta se sua conta está na UE, conecta o site a uma conta FastComments e pode enviar os comentários existentes do WordPress do site. Mantenha a página de configuração aberta até que o envio seja concluído. Cada etapa da configuração, bem como moderação, notificações e SSO, está descrita no [guia do WordPress](/guide-installation-wordpress.html).

#### Políticas de Plugins da Pagely

O FastComments não está na [lista de plugins não permitidos](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) da Pagely.

A Pagely [atualiza plugins do WordPress automaticamente](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), então novas versões do plugin FastComments são instaladas sem atualizações manuais.

#### Requisitos de Rede

Toda a comunicação entre o plugin e o FastComments é HTTPS de saída do servidor WordPress para `fastcomments.com`, ou `eu.fastcomments.com` para contas da UE. Os comentários são sincronizados de volta para o WordPress pelo servidor WordPress consultando o FastComments, então o FastComments não abre conexões de entrada para o site. A Pagely exige um ticket de suporte e uma entrada de allowlist de IP em seu WAF apenas para [conexões de entrada de sistemas externos](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), portanto nenhuma solicitação ao suporte da Pagely é necessária para o FastComments.