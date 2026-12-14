Existem alguns endpoints para obter as contagens, dependendo do que você precisa e se deseja obtê-las a partir de um navegador, servidor ou usando o
API SDK.

## Contagens Públicas de Comentários

Você pode obter as contagens públicas de comentários usando os widgets acima ou usando as APIs que eles utilizam. Essas APIs permanecem inalteradas desde 2019 e
nunca mudarão.

[inline-code-attrs-start title = 'Endpoint de Contagem Única'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Isso retornará uma estrutura como:

[inline-code-attrs-start title = 'Resposta do Endpoint de Contagem Única'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

A propriedade `postfix` está sempre incluída.

[inline-code-attrs-start title = 'Endpoint de Contagem em Lote'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Isso retornará uma estrutura como:

[inline-code-attrs-start title = 'Resposta do Endpoint de Contagem em Lote'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

O objeto `counts` é preenchido apenas para páginas que possuem contagens, então trate um `urlId` ausente em `counts` como zero comentários. Cada chave em `counts` é o `urlId` exatamente como você o enviou. O mapa `translations` está sempre presente, pois é usado pelo widget.

Você pode solicitar até 2.000 `urlIds` por chamada. Requisições com mais retornam um `422` com o código `too-many-ids`. Para obter contagens de mais páginas, divida-as em várias chamadas.

O endpoint em lote é a melhor maneira de exibir contagens para uma lista de páginas, como um índice de artigos ou uma página de categoria. Uma única chamada cobre toda a lista, seja do navegador ou do seu servidor. Não é necessária uma chave de API.

### Créditos

Cada chamada aos endpoints públicos de contagem usa um Small Widget Credit, e nenhum crédito de API. Uma chamada em lote usa um crédito independentemente de quantos `urlIds` ela inclua, então buscar as contagens de uma lista de 50 artigos em uma única chamada em lote custa 1 crédito em vez de 50.

### Comportamento do Endpoint Público / Cache

Os endpoints públicos possuem um mecanismo de cache de 60 segundos para lidar com picos de tráfego. Internamente, este é um cache LRU em memória por thread no servidor,
então você pode ver as contagens mudarem ligeiramente (subirem e depois voltarem temporariamente) quando as pessoas estão deixando muitos comentários.

Os endpoints públicos sempre retornam a contagem *total* de comentários, não a contagem de comentários raiz.

### APIs / SDK do Lado do Servidor

A maneira de obter comentários do seu servidor é chamar a [API de Páginas](/guide-api.html#page-structure) e obter o objeto da página, que contém a contagem total de comentários
e a contagem de comentários raiz. Fornecemos SDKs que permitem chamar esta API sem construir a requisição manualmente, e fornecem valores de retorno tipados.

`GET /api/v1/pages/by-url-id` retorna uma única página. `GET /api/v1/pages` retorna todas as páginas da sua conta em uma única resposta, sem paginação, então em um site com
muitas páginas ele é destinado a uma sincronização completa ocasional, não para renderizar contagens. Para exibir contagens de muitas páginas de uma vez, use o endpoint de contagem em lote acima.