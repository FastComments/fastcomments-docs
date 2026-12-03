### Preprost SSO

Preprost SSO je enostaven za uporabo, vendar zagotavlja manjšo varnost kot Varni SSO:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Ustvari podatke uporabnika
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Ustvari objekt SSO
$sso = new FastCommentsSSO(null, $userData);

// Pridobi žeton za posredovanje FastComments
$token = $sso->prepareToSend();
```

### Varni SSO

Varni SSO zagotavlja izboljšano varnost s preverjanjem HMAC:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Ustvari podatke uporabnika
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Po potrebi dodaj neobvezne podatke
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Ustvari objekt SSO s svojim API ključem
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Pridobi žeton za posredovanje FastComments
$token = $sso->prepareToSend();
```