## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| page | number | 否 |  |

## 响应

返回：[`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## 示例

[inline-code-attrs-start title = 'getHashTags 示例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// 不带可选的 page 参数调用
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// 带可选的 page 参数调用
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// 以正确的类型访问响应数据
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]