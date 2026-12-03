### Једноставни SSO

Једноставни SSO је лак за коришћење, али пружа мању безбедност од Сигурног SSO:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Креирање података о кориснику
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Креирање SSO објекта
$sso = new FastCommentsSSO(null, $userData);

// Добављање токена за слање FastComments-у
$token = $sso->prepareToSend();
```

### Сигурни SSO

Сигурни SSO пружа побољшану безбедност уз HMAC верификацију:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Креирање података о кориснику
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Додавање опционих података ако је потребно
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Креирање SSO објекта са вашим API кључем
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Добављање токена за слање FastComments-у
$token = $sso->prepareToSend();
```