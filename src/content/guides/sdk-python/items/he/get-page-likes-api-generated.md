מספר הלייקים של עמוד, אופציונלית עם המשתמשים שלחצו עליו.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| urlId | string | query | כן |  |
| includeUserInfo | string | query | לא | "public" משמיט משתמשים עם פרופילים פרטיים, "include-private" כולל אותם. |

## תשובה

מחזיר: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_page_likes_api_response.py)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_page_likes'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_page_likes_api_response import GetPageLikesAPIResponse
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# הגדרת ה-host היא אופציונלית וברירת המחדל היא https://fastcomments.com
# ראה configuration.py לרשימת כל פרמטרי התצורה הנתמכים.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# הלקוח חייב להגדיר את פרמטרי האימות וההרשאה
# בהתאם למדיניות האבטחה של שרת ה-API.
# דוגמאות לכל שיטת אימות מופיעות למטה, השתמש בדוגמה
# שמתאימה לתרחיש האימות שלך.

# הגדרת הרשאת מפתח API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# הסר את ההערה למטה כדי להגדיר קידומת (למשל Bearer) עבור מפתח API, במידת הצורך
# configuration.api_key_prefix['api_key'] = 'Bearer'

# השתמש ב-context עם מופע של לקוח ה-API
with client.ApiClient(configuration) as api_client:
    # יצירת מופע של מחלקת ה-API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | \"public\" משמיט משתמשים עם פרופילים פרטיים, \"include-private\" כולל אותם. (אופציונלי)

    try:
        api_response = api_instance.get_page_likes(tenant_id, url_id, include_user_info=include_user_info)
        print("The response of DefaultApi->get_page_likes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_page_likes: %s\n" % e)
[inline-code-end]