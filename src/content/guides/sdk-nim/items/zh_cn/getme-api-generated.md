标识当前使用的凭据：其所属的租户，以及对于 OAuth 令牌，授权该令牌的用户。
集成使用此接口来测试连接并为其添加标签。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |

## 响应

返回：[`Option[GetMeResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_me_response.nim)

## 示例

[inline-code-attrs-start title = 'getMe 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getMe(
  tenantId = "my-tenant-123"
)

if response.isSome:
  let me = response.get()
  echo "当前用户: ", me
else:
  echo "获取用户信息失败: ", httpResponse.status
[inline-code-end]