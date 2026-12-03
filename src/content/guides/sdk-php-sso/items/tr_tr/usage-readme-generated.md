### Basit SSO

Basit SSO kullanımı kolaydır, ancak Güvenli SSO'ya göre daha az güvenlik sağlar:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Kullanıcı verisi oluştur
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// SSO nesnesini oluştur
$sso = new FastCommentsSSO(null, $userData);

// FastComments'e iletilecek token'ı al
$token = $sso->prepareToSend();
```

### Güvenli SSO

Güvenli SSO, HMAC doğrulaması ile gelişmiş güvenlik sağlar:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Kullanıcı verisi oluştur
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Gerekirse isteğe bağlı veri ekle
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// API anahtarınızla SSO nesnesini oluştur
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// FastComments'e iletilecek token'ı al
$token = $sso->prepareToSend();
```