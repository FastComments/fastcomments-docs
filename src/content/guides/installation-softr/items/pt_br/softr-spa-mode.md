Os apps Softr Classic têm um modo de aplicativo de página única (SPA) em `Settings`, `Advanced`. Ele fica desativado por padrão. Quando ativado, o app navega entre as páginas sem recarregar a página inteira.

No modo SPA, o código no cabeçalho e rodapé do nível do app é executado apenas uma vez, no primeiro carregamento da página. Mantenha o código do FastComments no bloco Custom Code de cada página e não o mova para as configurações de código personalizado do nível do app.

O script do FastComments remove o widget quando seu elemento é removido da página, então os snippets deste guia não precisam de código de limpeza.