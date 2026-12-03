### Απλό SSO

Το Απλό SSO είναι εύκολο στη χρήση, αλλά προσφέρει λιγότερη ασφάλεια από το Ασφαλές SSO:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// Δημιουργία δεδομένων χρήστη
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// Δημιουργία του αντικειμένου SSO
$sso = new FastCommentsSSO(null, $userData);

// Λήψη του token για διαβίβαση στο FastComments
$token = $sso->prepareToSend();
```

### Ασφαλές SSO

Το Ασφαλές SSO παρέχει ενισχυμένη ασφάλεια με επαλήθευση HMAC:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// Δημιουργία δεδομένων χρήστη
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// Προσθήκη προαιρετικών δεδομένων αν χρειάζεται
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// Δημιουργία του αντικειμένου SSO με το API key σας
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// Λήψη του token για διαβίβαση στο FastComments
$token = $sso->prepareToSend();
```