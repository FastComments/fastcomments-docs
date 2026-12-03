就地编辑投票，同时保留其计票数据：更改问题、重新标记选项、关闭或重新打开投票，或更改谁可以查看投票者。选项通过 id 定位 - 若要添加、删除或重新排序选项，请 PUT 完整列表。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | path | 是 |  |

## 响应

返回：[`SavePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/save_poll_response.py)

## 示例

[inline-code-attrs-start title = 'patch_poll 示例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.comment_poll_patch import CommentPollPatch
from client.models.save_poll_response import SavePollResponse
from client.rest import ApiException
from pprint import pprint

# 定义 host 是可选的，默认为 https://fastcomments.com
# 有关所有支持的配置参数列表，请参见 configuration.py。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# 客户端必须根据 API 服务器的安全策略
# 配置身份验证和授权参数。
# 下面提供了每种身份验证方法的示例，请使用
# 满足您的身份验证用例的示例。

# 配置 API 密钥授权：api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 如有需要，取消下面的注释以设置 API 密钥的前缀（例如 Bearer）
# configuration.api_key_prefix['api_key'] = 'Bearer'

# 使用 API 客户端实例进入上下文
with client.ApiClient(configuration) as api_client:
    # 创建 API 类的实例
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    comment_poll_patch = client.CommentPollPatch() # CommentPollPatch | 

    try:
        api_response = api_instance.patch_poll(tenant_id, comment_id, comment_poll_patch)
        print("The response of DefaultApi->patch_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->patch_poll: %s\n" % e)
[inline-code-end]