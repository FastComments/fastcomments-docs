### 简单 SSO

简单 SSO 使用起来非常简单直接，但安全性不如安全 SSO：

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SimpleSSOUserData;

// 创建用户数据
$userData = SimpleSSOUserData::create(
    'username123',
    'user@example.com',
    'https://example.com/avatar.png'
);

// 创建 SSO 对象
$sso = new FastCommentsSSO(null, $userData);

// 获取要传递给 FastComments 的令牌
$token = $sso->prepareToSend();
```

### 安全 SSO

安全 SSO 通过 HMAC 验证提供增强的安全性：

```php
use FastComments\SSO\FastCommentsSSO;
use FastComments\SSO\SecureSSOUserData;

// 创建用户数据
$userData = SecureSSOUserData::create(
    'user-123',
    'user@example.com',
    'username123',
    'https://example.com/avatar.png'
);

// 如有需要，添加可选数据
$userData->isAdmin = true;
$userData->groupIds = ['group-1', 'group-2'];

// 使用您的 API 密钥创建 SSO 对象
$sso = FastCommentsSSO::createSecure('your-api-key', $userData);

// 获取要传递给 FastComments 的令牌
$token = $sso->prepareToSend();
```