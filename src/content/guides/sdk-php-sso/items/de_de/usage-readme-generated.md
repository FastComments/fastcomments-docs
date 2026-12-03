### Simple SSO

Simple SSO ist unkompliziert zu verwenden, bietet jedoch weniger Sicherheit als Secure SSO:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Benutzerdaten erstellen
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Das SSO-Objekt erstellen
$sso = new FastCommentsSSO(null, $userData);

// Das Token abrufen, das an FastComments übergeben werden soll
$token = $sso->prepareToSend();
```

### Secure SSO

Secure SSO bietet erhöhte Sicherheit durch HMAC-Verifizierung:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Benutzerdaten erstellen
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Optionale Daten hinzufügen, falls benötigt
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Das SSO-Objekt mit Ihrem API-Schlüssel erstellen
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Das Token abrufen, das an FastComments übergeben werden soll
$token = $sso->prepareToSend();
```