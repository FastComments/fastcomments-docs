### 401 Неовлашћени грешке

Ако добијате 401 грешке приликом коришћења аутентификованог API-ја:

1. **Проверите свој API кључ**: Уверите се да користите исправан API кључ са свог FastComments контролне табле
2. **Проверите ID станара (tenant ID)**: Уверите се да се tenant ID поклапа са вашим налогом
3. **Формат API кључа**: API кључ треба да се проследи у Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### Проблеми са SSO токенима

Ако SSO токени не раде:

1. **Користите сигурни режим за продукцију**: Увек користите `FastCommentsSSO::new_secure()` са својим API кључем за продукцију
2. **Само на серверу**: Генеришите SSO токене на свом серверу, никада не излажите свој API кључ клијентима
3. **Проверите податке корисника**: Уверите се да су сва обавезна поља (id, email, username) наведена

### Грешке асинхроног извршавања (runtime)

SDK користи tokio за асинхроне операције. Обавезно:

1. Додајте tokio у своје зависности:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Користите tokio runtime:
```rust
#[tokio::main]
async fn main() {
    // Ваш асинхрони код овде
}
```