עבודות האצווה של הדייר (ייבוא, ייצוא, העברות דפים...), מהחדש לישן.

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| type | string | query | No | רק עבודות מהסוג הזה, לדוגמה migrate-pages. |
| status | string | query | No | רק עבודות בסטטוס הזה: requested, running, success או failed. |
| skip | integer | query | No | כמה עבודות לדלג עליהן, לצורך עימוד. |

## תשובה

מחזיר: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_batch_jobs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# הגדרת המארח היא אופציונלית וברירת המחדל היא https://fastcomments.com
# ראו configuration.py לרשימת כל פרמטרי התצורה הנתמכים.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# הלקוח חייב להגדיר את פרמטרי האימות וההרשאה
# בהתאם למדיניות האבטחה של שרת ה-API.
# להלן דוגמאות לכל שיטת אימות, השתמשו בדוגמה
# המתאימה למקרה השימוש שלכם.

# הגדרת הרשאת מפתח API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# הסירו הערה למטה כדי להגדיר קידומת (למשל Bearer) למפתח API, במידת הצורך
# configuration.api_key_prefix['api_key'] = 'Bearer'

# היכנסו להקשר עם מופע של לקוח ה-API
with client.ApiClient(configuration) as api_client:
    # יצירת מופע של מחלקת ה-API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | רק עבודות מהסוג הזה, לדוגמה migrate-pages. (optional)
    status = 'status_example' # str | רק עבודות בסטטוס הזה: requested, running, success או failed. (optional)
    skip = 56 # int | כמה עבודות לדלג עליהן, לצורך עימוד. (optional)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]