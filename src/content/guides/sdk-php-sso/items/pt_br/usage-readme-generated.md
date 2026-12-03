### SSO Simples

O SSO Simples é fácil de usar, mas oferece menos segurança que o SSO Seguro:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Criar os dados do usuário
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Criar o objeto SSO
$sso = new FastCommentsSSO(null, $userData);

// Obter o token para passar ao FastComments
$token = $sso->prepareToSend();
```

### SSO Seguro

O SSO Seguro oferece segurança aprimorada com verificação HMAC:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Criar os dados do usuário
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Adicionar dados opcionais, se necessário
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Criar o objeto SSO com sua chave de API
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Obter o token para passar ao FastComments
$token = $sso->prepareToSend();
```