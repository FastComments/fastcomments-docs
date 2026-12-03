### Χρήση Πιστοποιημένων APIs (DefaultApi)

**Σημαντικό:** Πρέπει να ορίσετε το API key σας στο Configuration πριν κάνετε πιστοποιημένα αιτήματα. Αν δεν το κάνετε, τα αιτήματα θα αποτύχουν με σφάλμα 401.

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# Δημιουργία και ρύθμιση του API client
config = Configuration()
config.host = "https://fastcomments.com"

# ΑΠΑΙΤΕΙΤΑΙ: Ορίστε το API key σας (το παίρνετε από το dashboard του FastComments)
config.api_key = {"api_key": "YOUR_API_KEY_HERE"}

# Δημιουργία του API instance με τον ρυθμισμένο client
api_client = ApiClient(configuration=config)
api = DefaultApi(api_client)

# Τώρα μπορείτε να κάνετε πιστοποιημένες κλήσεις API
try:
    # Παράδειγμα: Προσθήκη χρήστη SSO
    user_data = CreateAPISSOUserData(
        id="user-123",
        email="user@example.com",
        display_name="John Doe"
    )

    response = api.add_sso_user("YOUR_TENANT_ID", user_data)
    print(f"User created: {response}")

except Exception as e:
    print(f"Error: {e}")
    # Συνηθισμένα σφάλματα:
    # - 401: Το API key λείπει ή είναι άκυρο
    # - 400: Η επικύρωση του αιτήματος απέτυχε
```

### Χρήση Δημόσιων APIs (PublicApi)

Τα δημόσια endpoints δεν απαιτούν πιστοποίηση:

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

### Χρήση του Πίνακα Εποπτείας (ModerationApi)

Το `ModerationApi` τροφοδοτεί τον πίνακα εποπτείας (moderator dashboard). Οι μέθοδοι καλούνται εκ μέρους ενός moderator περνώντας ένα token `sso`:

```python
from client import ApiClient, Configuration, ModerationApi
from client.api.moderation_api import GetCountOptions

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
moderation_api = ModerationApi(api_client)

try:
    # Μέτρηση των σχολίων που περιμένουν εποπτεία
    response = moderation_api.get_count(GetCountOptions(sso="SSO_TOKEN"))
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### Χρήση SSO (Single Sign-On)

Το SDK περιλαμβάνει βοηθητικά εργαλεία για τη δημιουργία ασφαλών SSO tokens:

```python
from sso import FastCommentsSSO, SecureSSOUserData

# Δημιουργία δεδομένων χρήστη (το id, το email και το username είναι υποχρεωτικά)
user_data = SecureSSOUserData(
    id="user-123",
    email="user@example.com",
    username="johndoe",
    avatar="https://example.com/avatar.jpg"
)

# Υπογράψτε το με το API secret σας (HMAC-SHA256)
sso = FastCommentsSSO.new_secure("YOUR_API_SECRET", user_data)

# Δημιουργήστε το SSO token για να το περάσετε στο widget ή σε κλήση API
sso_token = sso.create_token()

# Χρησιμοποιήστε αυτό το token στο frontend σας ή περάστε το σε κλήσεις API
print(f"SSO Token: {sso_token}")
```

Για απλό SSO (λιγότερο ασφαλές, για δοκιμές):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Ζωντανές Συνδρομές (PubSub)

Η ενότητα `pubsub` σας επιτρέπει να συνδρομηθείτε σε γεγονότα σχολίων σε πραγματικό χρόνο (νέα σχόλια, ψήφοι, επεξεργασίες, ειδοποιήσεις κ.λπ.) μέσω WebSocket, αντικατοπτρίζοντας το `LiveEventSubscriber` του FastComments Java SDK. Απαιτεί το extra `pubsub`, το οποίο προσθέτει έναν WebSocket client πάνω στον δημιουργημένο API client:

```bash
pip install "fastcomments[pubsub] @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2"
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
    user_id_ws="a-unique-presence-id",  # π.χ. ένα UUID για αυτή τη συνεδρία
    handle_live_event=handle_live_event,
    on_connection_status_change=lambda connected, last_event_time: print(
        f"connected={connected}"
    ),
    region=None,  # ορίστε "eu" για την περιοχή ΕΕ
)

# ...αργότερα, όταν δεν θέλετε πλέον ενημερώσεις:
result.close()
```

Ο subscriber εκτελεί τη σύνδεση σε ένα background daemon thread, επανασυνδέεται διαφανώς με jitter, και ανακτά τυχόν γεγονότα που χάθηκαν όσο ήταν αποσυνδεδεμένος από το endpoint του event-log κατά την επανασύνδεση. Περάστε μια προαιρετική callback `can_see_comments` (`List[str] -> Dict[str, str]`, που επιστρέφει τα ids που ο χρήστης ΔΕΝ μπορεί να δει) για να φιλτράρετε γεγονότα για σχόλια που ο χρήστης δεν επιτρέπεται να δει. Ορίστε `disable_live_commenting=True` για να κάνετε το `subscribe_to_changes` no-op που επιστρέφει `None`.

### Συνηθισμένα Προβλήματα

1. **Σφάλμα 401 "missing-api-key"**: Βεβαιωθείτε ότι ορίσατε `config.api_key = {"api_key": "YOUR_KEY"}` πριν δημιουργήσετε το instance του DefaultApi.
2. **Λάθος κλάση API**: Χρησιμοποιήστε το `DefaultApi` για πιστοποιημένα αιτήματα server-side, το `PublicApi` για αιτήματα client-side/δημόσια, και το `ModerationApi` για αιτήματα του πίνακα εποπτείας moderator.
3. **Σφάλματα εισαγωγής (import)**: Βεβαιωθείτε ότι κάνετε εισαγωγή από το σωστό module:
   - API client: `from client import ...`
   - Βοηθητικά εργαλεία SSO: `from sso import ...`
   - Ζωντανές συνδρομές: `from pubsub import ...` (απαιτεί το extra `pubsub`)