## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| tag | string | Sim |  |
| updateHashTagBody | UpdateHashTagBody | Não |  |

## Resposta

Retorna: [`UpdateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/UpdateHashTagResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de patchHashTag'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'demo_muMbxsnPP';

const updateHashTagBody: UpdateHashTagBody = {
    newTag: 'support',
    urlId: 'https://example.com/blog/post-123'
};

const result: UpdateHashTagResponse = await patchHashTag(tenantId, 'general', updateHashTagBody);

const status: APIStatus = result.status;
const updatedTag: APIHashTag = result.hashTag;

const minimalUpdate: UpdateHashTagResponse = await patchHashTag(tenantId, 'bug-reports');
[inline-code-end]