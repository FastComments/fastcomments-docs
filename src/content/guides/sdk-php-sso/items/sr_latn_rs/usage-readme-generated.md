### Jednostavan SSO

Jednostavan SSO je lak za korišćenje, ali pruža manju bezbednost od Sigurnog SSO-a:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Kreiranje podataka o korisniku
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Kreiranje SSO objekta
$sso = new FastCommentsSSO(null, $userData);

// Dobijanje tokena koji se prosleđuje FastComments-u
$token = $sso->prepareToSend();
```

### Siguran SSO

Siguran SSO pruža poboljšanu bezbednost sa HMAC verifikacijom:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Kreiranje podataka o korisniku
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Dodavanje opcionih podataka ako je potrebno
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Kreiranje SSO objekta sa vašim API ključem
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Dobijanje tokena koji se prosleđuje FastComments-u
$token = $sso->prepareToSend();
```