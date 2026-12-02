Um campo Boolean no tipo de conteúdo permite que editores desativem comentários para entradas individuais. O frontend lê o campo e renderiza o widget apenas quando os comentários estão habilitados.

#### Adicionar o Campo no Content-Type Builder

O Content-Type Builder está disponível apenas quando o Strapi está em execução no modo de desenvolvimento.

1. Abra o Content-Type Builder e selecione o tipo de coleção, por exemplo Article.
2. Clique em Add another field e escolha Boolean.
3. Insira `commentsEnabled` como o nome. Nas configurações avançadas, defina o valor padrão como `true`.
4. Clique em Finish e, em seguida, clique em Save.

O Content-Type Builder grava o campo no arquivo `schema.json` do tipo de conteúdo, por exemplo `src/api/article/content-types/article/schema.json`. O atributo também pode ser adicionado diretamente a esse arquivo:

[inline-code-attrs-start title = 'atributo do schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Verificar o Campo no Frontend

A API REST retorna o campo junto com os outros campos da entrada. Na página Next.js do Passo 2, renderize o componente `FastComments` apenas quando o campo não for `false`:

[inline-code-attrs-start title = 'Renderização Condicional'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

Se você estiver logado no FastComments, o trecho acima contém seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

A verificação usa `!== false` para que entradas sem valor para o campo, como entradas criadas antes de o campo ser adicionado, ainda exibam comentários.

Ocultar o widget não exclui os comentários existentes da entrada. Eles são exibidos novamente quando o campo volta a ser `true`.