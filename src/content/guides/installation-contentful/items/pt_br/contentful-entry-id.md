Cada entrada do Contentful tem um ID único em sua propriedade `sys.id`. As propriedades `sys` do Contentful não podem ser editadas, então o ID permanece o mesmo quando um editor altera o slug, o título ou qualquer outro campo da entrada. Passar `sys.id` para o FastComments como `urlId` mantém o thread de comentários da entrada vinculado à entrada quando o slug ou a estrutura de URL do site mudam.

Os exemplos neste guia usam a biblioteca JavaScript do Contentful, `contentful`, que roda no Node.js e no navegador:

[inline-code-attrs-start title = 'Instalar a biblioteca Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

O módulo a seguir cria um cliente da Content Delivery API e busca uma entrada de post de blog pelo seu slug. Ele assume um content type com o ID `blogPost` que possui um campo `slug`. O ID do space e o token de acesso da Content Delivery API são lidos de variáveis de ambiente.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` retorna uma coleção cujo array `items` contém as entradas correspondentes. Cada entrada tem um objeto `sys`, que contém o ID, e um objeto `fields` com os valores dos campos do content type. Para a entrada retornada acima, o ID do thread de comentários é `entry.sys.id`, por exemplo `5PeGS2SoZGSa4GuiQsigQu`.

Requisitos da Content Delivery API que se aplicam a esta consulta:

- `content_type` é obrigatório sempre que a consulta filtrar por `fields`.
- O filtro de igualdade `'fields.slug': slug` não funciona em campos de texto longo (tipo de API `Text`). O campo slug deve ser um campo de texto curto (tipo de API `Symbol`).