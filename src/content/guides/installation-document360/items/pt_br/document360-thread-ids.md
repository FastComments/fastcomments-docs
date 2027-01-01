O código define `urlId`, que identifica o thread de comentários, como o caminho do artigo. Por exemplo, o artigo em `https://docs.example.com/docs/set-up-billing` tem o `urlId` `/docs/set-up-billing`. Parâmetros de consulta, o hash da URL e o domínio não fazem parte do valor.

- Alterar o slug de um artigo muda seu caminho, e o artigo passa a exibir um novo thread vazio. Uma regra de redirecionamento no Document360 não move os comentários. Alterar apenas o título não altera o slug.
- Um artigo no idioma padrão pode estar disponível tanto com quanto sem o código de idioma na URL, como `/docs/en/set-up-billing` e `/docs/set-up-billing`. O código remove o código de idioma padrão do caminho para que ambas as URLs exibam o mesmo thread.
- Traduções em outros idiomas mantêm o código de idioma no caminho, então cada tradução tem seu próprio thread.

Alterar `DEFAULT_LANGUAGE` depois que comentários forem deixados altera o `urlId` de alguns artigos, que então exibem um thread diferente.

Consulte a [documentação do urlId](/guide-customizations-and-configuration.html#url-id) para mais informações.