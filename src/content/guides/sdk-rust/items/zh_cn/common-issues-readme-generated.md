### 401 未授权错误

如果您在使用需要身份验证的 API 时遇到 401 错误：

1. **检查您的 API 密钥**：确保您使用的是 FastComments 控制面板中的正确 API 密钥
2. **验证租户 ID**：确保租户 ID 与您的账户匹配
3. **API 密钥格式**：API 密钥应通过 Configuration 传入：

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### SSO 令牌问题

如果 SSO 令牌无法正常工作：

1. **在生产环境中使用安全模式**：在生产环境中始终使用带有您的 API 密钥的 `FastCommentsSSO::new_secure()`
2. **仅在服务器端**：在您的服务器上生成 SSO 令牌，切勿将 API 密钥暴露给客户端
3. **检查用户数据**：确保提供了所有必填字段（id、email、username）

### 异步运行时错误

该 SDK 使用 tokio 进行异步操作。请务必：

1. 将 tokio 添加到您的依赖项中：
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. 使用 tokio 运行时：
```rust
#[tokio::main]
async fn main() {
    // 您的异步代码写在这里
}
```