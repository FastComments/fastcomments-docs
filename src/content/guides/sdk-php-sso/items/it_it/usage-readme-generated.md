### SSO Semplice

SSO Semplice è semplice da usare, ma offre meno sicurezza rispetto a SSO Sicuro:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Crea i dati utente
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Crea l'oggetto SSO
$sso = new FastCommentsSSO(null, $userData);

// Ottieni il token da passare a FastComments
$token = $sso->prepareToSend();
```

### SSO Sicuro

SSO Sicuro offre una sicurezza avanzata con verifica HMAC:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Crea i dati utente
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Aggiungi dati opzionali se necessario
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Crea l'oggetto SSO con la tua chiave API
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Ottieni il token da passare a FastComments
$token = $sso->prepareToSend();
```