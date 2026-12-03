### Простий SSO

Простий SSO легко використовувати, але він забезпечує менший рівень безпеки, ніж захищений SSO:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Створення даних користувача
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Створення об'єкта SSO
$sso = new FastCommentsSSO(null, $userData);

// Отримання токена для передачі у FastComments
$token = $sso->prepareToSend();
```

### Захищений SSO

Захищений SSO забезпечує підвищену безпеку за допомогою HMAC-верифікації:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Створення даних користувача
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Додавання необов'язкових даних за потреби
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Створення об'єкта SSO з вашим API-ключем
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Отримання токена для передачі у FastComments
$token = $sso->prepareToSend();
```