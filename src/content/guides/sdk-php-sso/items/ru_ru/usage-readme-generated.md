### Простой SSO

Простой SSO прост в использовании, но обеспечивает меньшую безопасность, чем защищённый SSO:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Создание данных пользователя
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Создание объекта SSO
$sso = new FastCommentsSSO(null, $userData);

// Получение токена для передачи в FastComments
$token = $sso->prepareToSend();
```

### Защищённый SSO

Защищённый SSO обеспечивает повышенную безопасность с проверкой HMAC:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Создание данных пользователя
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Добавление необязательных данных при необходимости
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Создание объекта SSO с вашим API-ключом
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Получение токена для передачи в FastComments
$token = $sso->prepareToSend();
```