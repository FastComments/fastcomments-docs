מנויה URL לאירוע תגובה (REST hook subscribe). רישום אותו URL שוב לאותו אירוע ודומיין מחזיר את המינוי הקיים. המשלוחים חתומים ב-HMAC, ראו את מדריך ה-webhooks; כותרת ה-`token` הישנה לעולם אינה נשלחת למינויי API.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |

## תשובה

מחזיר: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_webhook_response.py)

## דוגמה

[inline-code-attrs-start title = 'דוגמת create_webhook'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_webhook_params import CreateWebhookParams
from client.models.create_webhook_response import CreateWebhookResponse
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
# המתאימה לתרחיש האימות שלכם.

# הגדרת הרשאת מפתח API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# הסירו הערה למטה כדי להגדיר קידומת (למשל Bearer) למפתח API, במידת הצורך
# configuration.api_key_prefix['api_key'] = 'Bearer'

# היכנסו להקשר עם מופע של לקוח ה-API
with client.ApiClient(configuration) as api_client:
    # יצירת מופע של מחלקת ה-API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    create_webhook_params = client.CreateWebhookParams() # CreateWebhookParams | 

    try:
        api_response = api_instance.create_webhook(tenant_id, create_webhook_params)
        print("The response of DefaultApi->create_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->create_webhook: %s\n" % e)
[inline-code-end]