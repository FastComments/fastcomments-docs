## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| tag | string | 是 |  |
| updateHashTagBody | UpdateHashTagBody | 否 |  |

## 回應

回傳:[`UpdateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/UpdateHashTagResponse.ts)

## 範例

[inline-code-attrs-start title = 'patchHashTag 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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