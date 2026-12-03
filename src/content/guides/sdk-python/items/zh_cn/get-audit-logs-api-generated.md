## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要读取审计日志的租户。 |
| limit | integer | query | 否 | 返回多少条日志。最大 10000，默认 1000。 |
| skip | integer | query | 否 | 跳过多少条日志，用于分页。 |
| order | string | query | 否 | 事件时间的排序方向。默认为 DESC（最新在前）。 |
| after | integer | query | 否 |  |
| before | integer | query | 否 |  |
| username | string | query | 否 | 仅返回由该用户名执行的事件。 |
| ip | string | query | 否 | 仅返回来自该 IP 地址的事件。 |
| crudType | string | query | 否 | 仅返回该类型的事件：c、r、u、d 或 login。 |
| resourceName | string | query | 否 | 仅返回该资源的事件，例如 User 或 Moderator。 |
| targetId | string | query | 否 | 仅返回受影响对象具有此 id 的事件。 |
| target | string | query | 否 | 对受影响对象的标签进行不区分大小写的子字符串匹配，例如用户名或电子邮件。 |
| includeManagedTenants | boolean | query | 否 | 同时返回该租户所管理的租户的事件。 |

## 响应

返回：[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## 示例

[inline-code-attrs-start title = 'get_audit_logs 示例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 要读取审计日志的租户。
    limit = 56 # int | 返回多少条日志。最大 10000，默认 1000。 (optional)
    skip = 56 # int | 跳过多少条日志，用于分页。 (optional)
    order = client.SORTDIR() # SORTDIR | 事件时间的排序方向。默认为 DESC（最新在前）。 (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | 仅返回由该用户名执行的事件。 (optional)
    ip = 'ip_example' # str | 仅返回来自该 IP 地址的事件。 (optional)
    crud_type = 'crud_type_example' # str | 仅返回该类型的事件：c、r、u、d 或 login。 (optional)
    resource_name = 'resource_name_example' # str | 仅返回该资源的事件，例如 User 或 Moderator。 (optional)
    target_id = 'target_id_example' # str | 仅返回受影响对象具有此 id 的事件。 (optional)
    target = 'target_example' # str | 对受影响对象的标签进行不区分大小写的子字符串匹配，例如用户名或电子邮件。 (optional)
    include_managed_tenants = True # bool | 同时返回该租户所管理的租户的事件。 (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]