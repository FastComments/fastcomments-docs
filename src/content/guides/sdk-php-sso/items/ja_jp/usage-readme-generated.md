### シンプルSSO

シンプルSSOは使い方が簡単ですが、セキュアSSOよりもセキュリティが低くなります:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// ユーザーデータを作成
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// SSOオブジェクトを作成
$sso = new FastCommentsSSO(null, $userData);

// FastCommentsに渡すトークンを取得
$token = $sso->prepareToSend();
```

### セキュアSSO

セキュアSSOはHMAC検証による強化されたセキュリティを提供します:

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// ユーザーデータを作成
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// 必要に応じてオプションのデータを追加
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// APIキーを使ってSSOオブジェクトを作成
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// FastCommentsに渡すトークンを取得
$token = $sso->prepareToSend();
```