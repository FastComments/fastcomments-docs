### 간편 SSO

간편 SSO는 사용하기 쉽지만 Secure SSO보다 보안성이 낮습니다:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// 사용자 데이터 생성
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// SSO 객체 생성
$sso = new FastCommentsSSO(null, $userData);

// FastComments에 전달할 토큰 가져오기
$token = $sso->prepareToSend();
```

### 보안 SSO

보안 SSO는 HMAC 검증을 통해 향상된 보안을 제공합니다:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// 사용자 데이터 생성
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// 필요한 경우 선택적 데이터 추가
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// API 키로 SSO 객체 생성
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// FastComments에 전달할 토큰 가져오기
$token = $sso->prepareToSend();
```