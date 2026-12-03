## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| page | number | Não |  |

## Resposta

Retorna: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Chamada sem o parâmetro opcional page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Chamada com o parâmetro opcional page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Acesso aos dados da resposta com os tipos corretos
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]