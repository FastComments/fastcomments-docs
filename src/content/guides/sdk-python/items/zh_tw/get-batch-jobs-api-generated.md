租戶的批次工作(匯入、匯出、頁面遷移等),由新到舊排列。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| type | string | query | 否 | 僅限此類型的工作,例如 migrate-pages。 |
| status | string | query | 否 | 僅限處於此狀態的工作:requested、running、success 或 failed。 |
| skip | integer | query | 否 | 要跳過的工作數量,用於分頁。 |

## 回應

回傳:[`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## 範例

[inline-code-attrs-start title = 'get_batch_jobs 範例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# 定義主機是可選的,預設為 https://fastcomments.com
# 所有支援的設定參數清單請參閱 configuration.py。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# 用戶端必須依照 API 伺服器的安全政策
# 設定驗證與授權參數。
# 以下提供每種驗證方式的範例,請使用符合
# 您的驗證使用情境的範例。

# 設定 API 金鑰授權:api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 如有需要,取消以下註解以設定 API 金鑰的前綴(例如 Bearer)
# configuration.api_key_prefix['api_key'] = 'Bearer'

# 使用 API 用戶端實例進入 context
with client.ApiClient(configuration) as api_client:
    # 建立 API 類別的實例
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | 僅限此類型的工作,例如 migrate-pages。(可選)
    status = 'status_example' # str | 僅限處於此狀態的工作:requested、running、success 或 failed。(可選)
    skip = 56 # int | 要跳過的工作數量,用於分頁。(可選)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]