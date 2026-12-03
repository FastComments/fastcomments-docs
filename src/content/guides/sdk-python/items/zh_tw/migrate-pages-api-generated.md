將批次工作排入佇列，把留言、頁面及相關記錄從一個 urlId 或網域遷移到另一個。
「urlId」遷移僅比對完全相同的 urlId。「domain」遷移則會在每個 urlId 與 url 中進行尋找/取代。
輪詢 GET /api/v1/batch-jobs/{batchJobId}：完成後會包含每次遷移的結果以及 undoId。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |

## 回應

回傳：[`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## 範例

[inline-code-attrs-start title = 'migrate_pages 範例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.migrate_api_pages_data import MigrateAPIPagesData
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# 定義 host 是可選的，預設為 https://fastcomments.com
# 請參閱 configuration.py 以取得所有支援的設定參數清單。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# 用戶端必須依照 API 伺服器的安全政策
# 設定驗證與授權參數。
# 以下提供每種驗證方式的範例，請使用符合
# 您驗證使用情境的範例。

# 設定 API 金鑰授權：api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 如有需要，取消以下註解以設定 API 金鑰的前綴（例如 Bearer）
# configuration.api_key_prefix['api_key'] = 'Bearer'

# 使用 API 用戶端實例進入 context
with client.ApiClient(configuration) as api_client:
    # 建立 API 類別的實例
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    migrate_api_pages_data = client.MigrateAPIPagesData() # MigrateAPIPagesData | 

    try:
        api_response = api_instance.migrate_pages(tenant_id, migrate_api_pages_data)
        print("The response of DefaultApi->migrate_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->migrate_pages: %s\n" % e)
[inline-code-end]