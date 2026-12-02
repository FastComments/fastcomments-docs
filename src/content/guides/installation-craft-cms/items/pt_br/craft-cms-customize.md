O estilo e o comportamento do widget podem ser alterados para corresponder ao seu site, seja na página de personalização do widget do FastComments ou adicionando opções ao objeto de configuração no snippet.

Consulte a [Documentação de Personalização](/guide-customizations-and-configuration.html) para ver as opções disponíveis.

Para exibir usuários conectados do Craft como autores dos comentários, use o [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). O hash de verificação do SSO é um hash HMAC-SHA256 calculado com o seu segredo da API do FastComments, portanto ele deve ser gerado em código PHP do lado do servidor e passado para o template. Não o calcule em JavaScript no navegador nem exponha o segredo da API na saída de um template.