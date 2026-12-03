## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן | הטננט שעבורו ייקראו יומני ביקורת. |
| limit | integer | query | לא | כמה יומנים להחזיר. מקסימום 10000, ברירת מחדל 1000. |
| skip | integer | query | לא | כמה יומנים לדלג עליהם, לצורך עימוד. |
| order | string | query | לא | כיוון המיון לפי זמן האירוע. ברירת מחדל DESC (החדש ביותר ראשון). |
| after | integer | query | לא |  |
| before | integer | query | לא |  |
| username | string | query | לא | להחזיר רק אירועים שבוצעו על ידי שם משתמש זה. |
| ip | string | query | לא | להחזיר רק אירועים מכתובת IP זו. |
| crudType | string | query | לא | להחזיר רק אירועים מסוג זה: c, r, u, d, או login. |
| resourceName | string | query | לא | להחזיר רק אירועים עבור משאב זה, למשל User או Moderator. |
| targetId | string | query | לא | להחזיר רק אירועים שהאובייקט המושפע שלהם הוא בעל מזהה זה. |
| target | string | query | לא | התאמת תת-מחרוזת לא רגישה לרישיות על התווית של האובייקט המושפע, למשל שם משתמש או אימייל. |
| includeManagedTenants | boolean | query | לא | להחזיר גם אירועים מטננטים שטננט זה מנהל. |

## תגובה

מחזיר: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# הגדרת המארח היא אופציונלית וברירת המחדל היא https://fastcomments.com
# ראה configuration.py לרשימת כל פרמטרי התצורה הנתמכים.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# הלקוח חייב להגדיר את פרמטרי האימות וההרשאה
# בהתאם למדיניות האבטחה של שרת ה-API.
# דוגמאות לכל שיטת אימות מסופקות למטה, השתמש בדוגמה
# שמתאימה לתרחיש האימות שלך.

# הגדרת הרשאת מפתח API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# הסר את ההערה למטה כדי להגדיר קידומת (למשל Bearer) עבור מפתח API, במידת הצורך
# configuration.api_key_prefix['api_key'] = 'Bearer'

# הזן הקשר עם מופע של לקוח ה-API
with client.ApiClient(configuration) as api_client:
    # צור מופע של מחלקת ה-API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | הטננט שעבורו ייקראו יומני ביקורת.
    limit = 56 # int | כמה יומנים להחזיר. מקסימום 10000, ברירת מחדל 1000. (optional)
    skip = 56 # int | כמה יומנים לדלג עליהם, לצורך עימוד. (optional)
    order = client.SORTDIR() # SORTDIR | כיוון המיון לפי זמן האירוע. ברירת מחדל DESC (החדש ביותר ראשון). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | להחזיר רק אירועים שבוצעו על ידי שם משתמש זה. (optional)
    ip = 'ip_example' # str | להחזיר רק אירועים מכתובת IP זו. (optional)
    crud_type = 'crud_type_example' # str | להחזיר רק אירועים מסוג זה: c, r, u, d, או login. (optional)
    resource_name = 'resource_name_example' # str | להחזיר רק אירועים עבור משאב זה, למשל User או Moderator. (optional)
    target_id = 'target_id_example' # str | להחזיר רק אירועים שהאובייקט המושפע שלהם הוא בעל מזהה זה. (optional)
    target = 'target_example' # str | התאמת תת-מחרוזת לא רגישה לרישיות על התווית של האובייקט המושפע, למשל שם משתמש או אימייל. (optional)
    include_managed_tenants = True # bool | להחזיר גם אירועים מטננטים שטננט זה מנהל. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]