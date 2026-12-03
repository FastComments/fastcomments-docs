### SSO פשוט

SSO פשוט קל לשימוש, אך מספק פחות אבטחה מ-SSO מאובטח:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// יצירת נתוני משתמש
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// יצירת אובייקט ה-SSO
$sso = new FastCommentsSSO(null, $userData);

// קבלת הטוקן להעברה ל-FastComments
$token = $sso->prepareToSend();
```

### SSO מאובטח

SSO מאובטח מספק אבטחה משופרת עם אימות HMAC:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// יצירת נתוני משתמש
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// הוספת נתונים אופציונליים במידת הצורך
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// יצירת אובייקט ה-SSO עם מפתח ה-API שלך
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// קבלת הטוקן להעברה ל-FastComments
$token = $sso->prepareToSend();
```