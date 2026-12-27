在 FastComments 中设置 SAML 身份验证需要在您的管理后台和身份提供商（IdP）两端都进行配置。

### 前提条件

在配置 SAML 之前，请确保您已具备：

- FastComments Unlimited 套餐或自定义企业套餐。Creator、Flex 和 Pro 套餐不包含 SAML，但部分已拥有该功能的较旧 Flex 和 Pro 账户除外。
- 对您的 FastComments 账户的管理员访问权限
- 对您的身份提供商的管理员访问权限
- 您的 IdP 的 SAML 元数据或证书信息

### 访问 SAML 配置

1. 登录您的 [FastComments 管理后台](https://fastcomments.com/auth/my-account)
2. 在左侧边栏中导航至 **API/SSO Settings**
3. 点击 **SAML Config** 按钮

如果您没有看到 SAML Config 按钮，请确认：
- 您账户的套餐包含 SAML（Unlimited 或自定义企业套餐）
- 您拥有管理员权限
- 您的用户具有 API Admin 或 Admin Admin 角色

### 基本 SAML 配置

#### 启用 SAML 身份验证

1. 勾选 **Enable SAML Authentication** 复选框
2. 这将为您的租户激活 SAML，并使配置字段可用

#### 必填字段

**IdP Single Sign-On URL** *（必填）*
- 用户将被重定向进行身份验证的 URL
- 通常由您的身份提供商提供
- 示例：`https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *（必填）*
- 来自您的身份提供商的公共证书
- 用于验证 SAML 响应的真实性
- 必须包含带有 BEGIN/END 标记的完整证书
- 示例格式：
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### 可选字段

**IdP Entity ID / Issuer**
- 标识您的身份提供商
- 如果留空，默认为您的 FastComments URL
- 应与您在 IdP 中配置的 issuer 一致

### 高级配置

#### 安全设置

**Signature Algorithm**
- 默认为 SHA-256（推荐）
- 选项：SHA-1、SHA-256、SHA-512
- 应与您的 IdP 的配置一致

**Digest Algorithm**
- 默认为 SHA-256（推荐）
- 用于 SAML 响应中的摘要计算
- 应与您的 IdP 的配置一致

**Name ID Format**
- 默认为电子邮件地址格式
- 决定用户标识符的格式化方式
- 常见选项：Email Address、Persistent、Transient

#### 加密（可选）

**Private Key for Decryption**
- 仅当您的 IdP 加密 SAML 断言时才需要
- 粘贴您用于解密的私钥
- 大多数部署不需要断言加密

### 保存配置

1. 检查所有设置的准确性
2. 点击 **Save SAML Configuration**
3. 系统将验证您的配置
4. 如果成功，您将看到确认消息

### 后续步骤

保存您的 FastComments SAML 配置后：

1. 使用服务提供商（Service Provider）信息配置您的身份提供商
2. 测试身份验证流程
3. 根据需要设置用户角色和权限

启用 SAML 后，将显示您的 IdP 配置所需的服务提供商信息。