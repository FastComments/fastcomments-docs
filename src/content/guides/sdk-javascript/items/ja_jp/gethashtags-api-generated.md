## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| page | number | いいえ |  |

## レスポンス

戻り値: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## 例

[inline-code-attrs-start title = 'getHashTags の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// オプションの page パラメータなしで呼び出す
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// オプションの page パラメータを指定して呼び出す
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// 適切な型でレスポンスデータにアクセスする
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]