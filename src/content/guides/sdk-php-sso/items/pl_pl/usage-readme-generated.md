### Proste SSO

Proste SSO jest łatwe w użyciu, ale zapewnia mniejsze bezpieczeństwo niż Secure SSO:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Utwórz dane użytkownika
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Utwórz obiekt SSO
$sso = new FastCommentsSSO(null, $userData);

// Pobierz token do przekazania do FastComments
$token = $sso->prepareToSend();
```

### Secure SSO

Secure SSO zapewnia zwiększone bezpieczeństwo dzięki weryfikacji HMAC:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Utwórz dane użytkownika
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Dodaj opcjonalne dane, jeśli to konieczne
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Utwórz obiekt SSO z kluczem API
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Pobierz token do przekazania do FastComments
$token = $sso->prepareToSend();
```