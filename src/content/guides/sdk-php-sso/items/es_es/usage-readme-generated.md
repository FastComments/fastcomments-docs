### SSO Simple

SSO Simple es fácil de usar, pero proporciona menos seguridad que SSO Seguro:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Crear los datos del usuario
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Crear el objeto SSO
$sso = new FastCommentsSSO(null, $userData);

// Obtener el token para pasarlo a FastComments
$token = $sso->prepareToSend();
```

### SSO Seguro

SSO Seguro proporciona seguridad mejorada con verificación HMAC:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Crear los datos del usuario
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Añadir datos opcionales si es necesario
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Crear el objeto SSO con tu clave API
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Obtener el token para pasarlo a FastComments
$token = $sso->prepareToSend();
```