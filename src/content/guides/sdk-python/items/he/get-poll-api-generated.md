## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| commentId | string | path | כן |  |

## תגובה

מחזיר: [`GetPollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_response.py)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_poll'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_poll_response import GetPollResponse
from client.rest import ApiException
from pprint import pprint

# הגדרת המארח היא אופציונלית וברירת המחדל היא https://fastcomments.com
# ראו configuration.py לרשימת כל פרמטרי התצורה הנתמכים.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# הלקוח חייב להגדיר את פרמטרי האימות וההרשאה
# בהתאם למדיניות האבטחה של שרת ה-API.
# דוגמאות לכל שיטת אימות מופיעות למטה, השתמשו בדוגמה
# המתאימה למקרה השימוש שלכם.

# הגדרת הרשאת מפתח API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# אפשרו את השורה למטה כדי להגדיר קידומת (למשל Bearer) למפתח API, במידת הצורך
# configuration.api_key_prefix['api_key'] = 'Bearer'

# היכנסו להקשר עם מופע של לקוח ה-API
with client.ApiClient(configuration) as api_client:
    # יצירת מופע של מחלקת ה-API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 

    try:
        api_response = api_instance.get_poll(tenant_id, comment_id)
        print("The response of DefaultApi->get_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_poll: %s\n" % e)
[inline-code-end]