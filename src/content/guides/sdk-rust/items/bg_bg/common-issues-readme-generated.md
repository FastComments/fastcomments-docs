### 401 Unauthorized грешки

Ако получавате 401 грешки при използване на автентикираното API:

1. **Проверете вашия API ключ**: Уверете се, че използвате правилния API ключ от вашия FastComments dashboard
2. **Проверете tenant ID**: Уверете се, че tenant ID съвпада с вашия акаунт
3. **Формат на API ключа**: API ключът трябва да бъде предаден в Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### SSO Token проблеми

Ако SSO токените не работят:

1. **Използвайте secure mode за продукция**: Винаги използвайте `FastCommentsSSO::new_secure()` с вашия API ключ за продукционна среда
2. **Само от сървърната страна**: Генерирайте SSO токени на вашия сървър, никога не излагайте API ключа си на клиенти
3. **Проверете потребителските данни**: Уверете се, че всички задължителни полета (id, email, username) са предоставени

### Async Runtime грешки

SDK-то използва tokio за асинхронни операции. Уверете се, че:

1. Добавите tokio към зависимостите си:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Използвате tokio runtime:
```rust
#[tokio::main]
async fn main() {
    // Вашият асинхронен код тук
}
```