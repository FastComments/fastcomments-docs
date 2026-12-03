## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| createHashTagBody | CreateHashTagBody | Não |  |

## Resposta

Retorna: [`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateHashTagResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de addHashTag'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Cria uma hashtag para um tenant
const tenantId: string = '5a9d3d2c7b6f4e001234abcd';

const createHashTagBody: CreateHashTagBody = {
  hashTag: {
    tag: 'product-updates',
    url: 'https://www.fastcomments.com/blog/product-updates'
  }
};

const response: CreateHashTagResponse = await addHashTag(tenantId, createHashTagBody);

// Verifica o status resultante
const createdTag: APIHashTag | undefined = response.hashTag;
if (createdTag) {
  console.log(`Created hashtag: ${createdTag.tag}`);
}

// Opcional: chamar sem o corpo de criação para usar os padrões
const defaultResponse: CreateHashTagResponse = await addHashTag(tenantId);
[inline-code-end]