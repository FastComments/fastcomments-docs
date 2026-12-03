### Uporaba avtentificiranih API-jev (DefaultApi)

**Pomembno:** Pred izvajanjem avtentificiranih zahtev morate v Configuration nastaviti svoj API ključ. Če tega ne storite, bodo zahteve spodletele z napako 401.

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# Ustvari in konfiguriraj API odjemalec
config = Configuration()
config.host = "https://fastcomments.com"

# OBVEZNO: Nastavite svoj API ključ (pridobite ga v nadzorni plošči FastComments)
config.api_key = {"api_key": "YOUR_API_KEY_HERE"}

# Ustvari API instanco s konfiguriranim odjemalcem
api_client = ApiClient(configuration=config)
api = DefaultApi(api_client)

# Zdaj lahko izvajate avtentificirane API klice
try:
    # Primer: Dodaj SSO uporabnika
    user_data = CreateAPISSOUserData(
        id="user-123",
        email="user@example.com",
        display_name="John Doe"
    )

    response = api.add_sso_user("YOUR_TENANT_ID", user_data)
    print(f"User created: {response}")

except Exception as e:
    print(f"Error: {e}")
    # Pogoste napake:
    # - 401: API ključ manjka ali je neveljaven
    # - 400: Validacija zahteve ni uspela
```

### Uporaba javnih API-jev (PublicApi)

Javne končne točke ne zahtevajo avtentikacije:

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

### Uporaba nadzorne plošče za moderiranje (ModerationApi)

`ModerationApi` poganja nadzorno ploščo moderatorja. Metode se kličejo v imenu moderatorja z posredovanjem `sso` žetona:

```python
from client import ApiClient, Configuration, ModerationApi
from client.api.moderation_api import GetCountOptions

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
moderation_api = ModerationApi(api_client)

try:
    # Preštej komentarje, ki čakajo na moderiranje
    response = moderation_api.get_count(GetCountOptions(sso="SSO_TOKEN"))
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### Uporaba SSO (Single Sign-On)

SDK vključuje pripomočke za generiranje varnih SSO žetonov:

```python
from sso import FastCommentsSSO, SecureSSOUserData

# Ustvari podatke uporabnika (id, email in username so obvezni)
user_data = SecureSSOUserData(
    id="user-123",
    email="user@example.com",
    username="johndoe",
    avatar="https://example.com/avatar.jpg"
)

# Podpiši z API skrivnostjo (HMAC-SHA256)
sso = FastCommentsSSO.new_secure("YOUR_API_SECRET", user_data)

# Generiraj SSO žeton za posredovanje widgetu ali API klicu
sso_token = sso.create_token()

# Uporabi ta žeton v svoji frontend ali ga posreduj API klicem
print(f"SSO Token: {sso_token}")
```

Za preprost SSO (manj varen, za testiranje):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Žive naročnine (PubSub)

Modul `pubsub` omogoča naročanje na dogodke komentarjev v realnem času (novi komentarji, glasovi, urejanja, obvestila itd.) prek WebSocket, kar zrcali `LiveEventSubscriber` iz FastComments Java SDK. Zahteva `pubsub` dodatek, ki doda WebSocket odjemalca na vrhu generiranega API odjemalca:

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
    user_id_ws="a-unique-presence-id",  # npr. UUID za to sejo
    handle_live_event=handle_live_event,
    on_connection_status_change=lambda connected, last_event_time: print(
        f"connected={connected}"
    ),
    region=None,  # nastavite na "eu" za regijo EU
)

# ...kasneje, ko ne želite več posodobitev:
result.close()
```

Naročnik poganja povezavo na ozadnji demonski niti, transparentno se ponovno povezuje z naključnim zamikom (jitter) in ob ponovni povezavi pridobi vse dogodke, ki so bili zamujeni med prekinitvijo, s končne točke event-log. Posredujte neobvezen povratni klic `can_see_comments` (`List[str] -> Dict[str, str]`, ki vrne id-je, ki jih uporabnik NE sme videti), da filtrirate dogodke za komentarje, ki jih uporabnik ne sme ogledati. Nastavite `disable_live_commenting=True`, da postane `subscribe_to_changes` neoperativen in vrne `None`.

### Pogoste težave

1. **Napaka 401 "missing-api-key"**: Poskrbite, da nastavite `config.api_key = {"api_key": "YOUR_KEY"}` pred ustvarjanjem instance DefaultApi.
2. **Napačen API razred**: Uporabite `DefaultApi` za strežniške avtentificirane zahteve, `PublicApi` za odjemalske/javne zahteve in `ModerationApi` za zahteve nadzorne plošče moderatorja.
3. **Napake pri uvozu**: Poskrbite, da uvažate iz pravega modula:
   - API odjemalec: `from client import ...`
   - SSO pripomočki: `from sso import ...`
   - Žive naročnine: `from pubsub import ...` (potreben je dodatek `pubsub`)