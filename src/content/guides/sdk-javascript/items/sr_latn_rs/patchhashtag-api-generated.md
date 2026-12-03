## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| tag | string | Da |  |
| updateHashTagBody | UpdateHashTagBody | Ne |  |

## Odgovor

Vraća: [`UpdateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/UpdateHashTagResponse.ts)

## Primer

[inline-code-attrs-start title = 'patchHashTag Primer'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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