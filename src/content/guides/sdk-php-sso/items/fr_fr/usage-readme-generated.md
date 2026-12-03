### SSO Simple

Le SSO Simple est facile à utiliser, mais offre moins de sécurité que le SSO Sécurisé :

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Create user data
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Create the SSO object
$sso = new FastCommentsSSO(null, $userData);

// Get the token to pass to FastComments
$token = $sso->prepareToSend();
```

### SSO Sécurisé

Le SSO Sécurisé offre une sécurité renforcée avec la vérification HMAC :

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Create user data
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Add optional data if needed
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Create the SSO object with your API key
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Get the token to pass to FastComments
$token = $sso->prepareToSend();
```