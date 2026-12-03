### Jednostavni SSO

Jednostavni SSO je lagan za korištenje, ali pruža manju sigurnost od Sigurnog SSO-a:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Stvaranje korisničkih podataka
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Stvaranje SSO objekta
$sso = new FastCommentsSSO(null, $userData);

// Dohvat tokena za prosljeđivanje FastCommentsu
$token = $sso->prepareToSend();
```

### Sigurni SSO

Sigurni SSO pruža poboljšanu sigurnost s HMAC provjerom:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Stvaranje korisničkih podataka
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Dodavanje neobaveznih podataka ako je potrebno
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Stvaranje SSO objekta s vašim API ključem
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Dohvat tokena za prosljeđivanje FastCommentsu
$token = $sso->prepareToSend();
```