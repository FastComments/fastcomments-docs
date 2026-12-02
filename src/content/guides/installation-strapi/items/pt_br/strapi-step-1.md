No Strapi 5, um documento agrupa as versões de rascunho e publicadas de uma entrada para todos os locales, e a API REST identifica um documento pelo seu `documentId`. Usar o `documentId` como o ID da thread do FastComments mantém os comentários anexados à entrada quando seu slug, título ou URL mudam.

O frontend geralmente carrega uma entrada pelo seu slug. Os exemplos neste guia usam um collection type com o plural API ID `articles` e um campo `slug`. Substitua-os pelos nomes do seu próprio content type e campo.

[inline-code-attrs-start title = 'Encontrar uma Entrada por Slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

A resposta contém as entradas correspondentes no array `data`. Cada entrada inclui seu `documentId`:

[inline-code-attrs-start title = 'Resposta'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

Use `data[0].documentId` como o ID da thread. Não use o `id` numérico: no Strapi 5 ele difere entre os locales do mesmo documento.

#### Acesso à API REST

Os content types são privados por padrão. Para permitir que o frontend leia as entradas, faça uma das seguintes opções:

- No painel de administração, abra o plugin Users & Permissions > Roles, edite o papel Public, habilite a ação `find` para o content type e clique em Save.
- Crie um token Read-only em Settings > Global settings > API Tokens e envie-o no header `Authorization: Bearer <token>`. Envie o token apenas a partir de código do lado do servidor para que não seja exposto aos navegadores.

#### Conteúdo publicado e locales

A API REST retorna a versão publicada dos documentos, a menos que a requisição defina `status=draft`. O `documentId` é o mesmo para a versão de rascunho e a publicada.

Todos os locales de um documento compartilham um mesmo `documentId`, então cada locale de uma entrada mostra a mesma thread de comentários. Para manter uma thread separada por locale, combine os dois valores, por exemplo `documentId + '-' + locale`.

#### Strapi 4

No Strapi 4, a resposta da API REST não inclui `documentId`. Cada entrada tem um `id` numérico e seus campos estão aninhados sob `attributes`. Use `data[0].id` como o ID da thread e leia os campos de `data[0].attributes`.