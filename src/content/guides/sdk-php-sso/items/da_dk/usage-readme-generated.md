### Simple SSO

Simple SSO er ligetil at bruge, men giver mindre sikkerhed end Secure SSO:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Opret brugerdata
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Opret SSO-objektet
$sso = new FastCommentsSSO(null, $userData);

// Hent tokenet, der skal sendes til FastComments
$token = $sso->prepareToSend();
```

### Secure SSO

Secure SSO giver øget sikkerhed med HMAC-verificering:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Opret brugerdata
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Tilføj valgfrie data om nødvendigt
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Opret SSO-objektet med din API-nøgle
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Hent tokenet, der skal sendes til FastComments
$token = $sso->prepareToSend();
```