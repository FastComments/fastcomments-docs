### सिंपल SSO

सिंपल SSO का उपयोग करना आसान है, लेकिन यह सिक्योर SSO की तुलना में कम सुरक्षा प्रदान करता है:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// यूज़र डेटा बनाएँ
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// SSO ऑब्जेक्ट बनाएँ
$sso = new FastCommentsSSO(null, $userData);

// FastComments को भेजने के लिए टोकन प्राप्त करें
$token = $sso->prepareToSend();
```

### सिक्योर SSO

सिक्योर SSO, HMAC सत्यापन के साथ बेहतर सुरक्षा प्रदान करता है:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// यूज़र डेटा बनाएँ
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// आवश्यक हो तो वैकल्पिक डेटा जोड़ें
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// अपनी API की के साथ SSO ऑब्जेक्ट बनाएँ
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// FastComments को भेजने के लिए टोकन प्राप्त करें
$token = $sso->prepareToSend();
```