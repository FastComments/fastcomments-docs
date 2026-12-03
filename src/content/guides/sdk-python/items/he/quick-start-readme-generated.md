### שימוש ב-APIs מאומתים (DefaultApi)

**חשוב:** עליך להגדיר את מפתח ה-API שלך ב-Configuration לפני ביצוע בקשות מאומתות. אם לא תעשה זאת, הבקשות ייכשלו עם שגיאת 401.

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# Create and configure the API client
config = Configuration()
config.host = "https://fastcomments.com"

# REQUIRED: Set your API key (get this from your FastComments dashboard)
config.api_key = {"api_key": "YOUR_API_KEY_HERE"}

# Create the API instance with the configured client
api_client = ApiClient(configuration=config)
api = DefaultApi(api_client)

# Now you can make authenticated API calls
try:
    # Example: Add an SSO user
    user_data = CreateAPISSOUserData(
        id="user-123",
        email="user@example.com",
        display_name="John Doe"
    )

    response = api.add_sso_user("YOUR_TENANT_ID", user_data)
    print(f"User created: {response}")

except Exception as e:
    print(f"Error: {e}")
    # Common errors:
    # - 401: API key is missing or invalid
    # - 400: Request validation failed
```

### שימוש ב-APIs ציבוריים (PublicApi)

נקודות קצה ציבוריות אינן דורשות אימות:

```python
from client import ApiClient, Configuration, PublicApi

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
public_api = PublicApi(api_client)

try:
    response = public_api.get_comments_public("YOUR_TENANT_ID", "page-url-id")
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### שימוש בלוח הבקרה לפיקוח (ModerationApi)

ה-`ModerationApi` מפעיל את לוח הבקרה של המפקח. מתודות נקראות בשם מפקח על ידי העברת טוקן `sso`:

```python
from client import ApiClient, Configuration, ModerationApi
from client.api.moderation_api import GetCountOptions

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
moderation_api = ModerationApi(api_client)

try:
    # Count the comments awaiting moderation
    response = moderation_api.get_count(GetCountOptions(sso="SSO_TOKEN"))
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### שימוש ב-SSO (כניסה יחידה)

ה-SDK כולל כלי עזר ליצירת טוקני SSO מאובטחים:

```python
from sso import FastCommentsSSO, SecureSSOUserData

# Create user data (id, email, and username are required)
user_data = SecureSSOUserData(
    id="user-123",
    email="user@example.com",
    username="johndoe",
    avatar="https://example.com/avatar.jpg"
)

# Sign it with your API secret (HMAC-SHA256)
sso = FastCommentsSSO.new_secure("YOUR_API_SECRET", user_data)

# Generate the SSO token to pass to the widget or an API call
sso_token = sso.create_token()

# Use this token in your frontend or pass to API calls
print(f"SSO Token: {sso_token}")
```

עבור SSO פשוט (פחות מאובטח, לצורכי בדיקה):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### מנויים חיים (PubSub)

מודול ה-`pubsub` מאפשר לך להירשם לאירועי תגובות בזמן אמת (תגובות חדשות, הצבעות, עריכות, התראות וכו') דרך WebSocket, בדומה ל-`LiveEventSubscriber` של ה-SDK של FastComments ל-Java. הוא דורש את התוסף `pubsub`, שמוסיף לקוח WebSocket מעל לקוח ה-API שנוצר:

```bash
pip install "fastcomments[pubsub] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
```

```python
from pubsub import LiveEventSubscriber

subscriber = LiveEventSubscriber()

def handle_live_event(event):
    print(f"Live event: {event.type}")
    if event.comment:
        print(f"  comment: {event.comment.comment}")

result = subscriber.subscribe_to_changes(
    tenant_id_ws="YOUR_TENANT_ID",
    url_id="page-url-id",
    url_id_ws="page-url-id",
    user_id_ws="a-unique-presence-id",  # e.g. a UUID for this session
    handle_live_event=handle_live_event,
    on_connection_status_change=lambda connected, last_event_time: print(
        f"connected={connected}"
    ),
    region=None,  # set to "eu" for the EU region
)

# ...later, when you no longer want updates:
result.close()
```

המנוי מריץ את החיבור ברקע על דהימון (daemon thread), מתחבר מחדש באופן שקוף עם רנדומיזציה (jitter), ומביא אירועים שהוחמצו בזמן הניתוק מנקודת הקצה של יומן האירועים בעת ההתחברות מחדש. ניתן להעביר פונקציית callback אופציונלית `can_see_comments` (`List[str] -> Dict[str, str]`, שמחזירה את המזהים שהמשתמש אסור שיראה) כדי לסנן אירועים עבור תגובות שהמשתמש אינו מורשה לצפות בהן. הגדרת `disable_live_commenting=True` הופכת את `subscribe_to_changes` לפעולה ללא אפקט שמחזירה `None`.

### בעיות נפוצות

1. **שגיאת 401 "missing-api-key"**: ודא שהגדרת `config.api_key = {"api_key": "YOUR_KEY"}` לפני יצירת מופע ה-DefaultApi.
2. **מחלקת API שגויה**: השתמש ב-`DefaultApi` לבקשות מאומתות בצד השרת, ב-`PublicApi` לבקשות ציבוריות בצד הלקוח, וב-`ModerationApi` לבקשות של לוח הבקרה למפקחים.
3. **שגיאות ייבוא**: ודא שאתה מייבא מהמודול הנכון:
   - לקוח API: `from client import ...`
   - כלי עזר SSO: `from sso import ...`
   - מנויים חיים: `from pubsub import ...` (דורש את התוסף `pubsub`)