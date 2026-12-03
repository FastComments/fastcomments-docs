### Прост SSO

Простият SSO е лесен за използване, но осигурява по-малка сигурност от Secure SSO:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Създаване на потребителски данни
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Създаване на SSO обекта
$sso = new FastCommentsSSO(null, $userData);

// Получаване на токена за предаване към FastComments
$token = $sso->prepareToSend();
```

### Сигурен SSO

Secure SSO осигурява повишена сигурност с HMAC проверка:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Създаване на потребителски данни
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Добавяне на незадължителни данни, ако е необходимо
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Създаване на SSO обекта с вашия API ключ
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Получаване на токена за предаване към FastComments
$token = $sso->prepareToSend();
```