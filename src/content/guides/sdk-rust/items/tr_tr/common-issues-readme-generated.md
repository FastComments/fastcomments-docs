### 401 Yetkisiz Hataları

Kimlik doğrulamalı API'yi kullanırken 401 hataları alıyorsanız:

1. **API anahtarınızı kontrol edin**: FastComments panonuzdan doğru API anahtarını kullandığınızdan emin olun
2. **Tenant ID'yi doğrulayın**: Tenant ID'nin hesabınızla eşleştiğinden emin olun
3. **API anahtar formatı**: API anahtarı Configuration içinde iletilmelidir:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### SSO Token Sorunları

SSO token'ları çalışmıyorsa:

1. **Üretim için güvenli modu kullanın**: Üretim ortamında her zaman API anahtarınızla `FastCommentsSSO::new_secure()` kullanın
2. **Yalnızca sunucu tarafı**: SSO token'larını sunucunuzda oluşturun, API anahtarınızı asla istemcilere göstermeyin
3. **Kullanıcı verilerini kontrol edin**: Tüm zorunlu alanların (id, email, username) sağlandığından emin olun

### Async Runtime Hataları

SDK, async işlemler için tokio kullanır. Şunları yaptığınızdan emin olun:

1. Tokio'yu bağımlılıklarınıza ekleyin:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Tokio runtime'ını kullanın:
```rust
#[tokio::main]
async fn main() {
    // Async kodunuz burada
}
```