### 401 Unauthorized Fehler

Wenn Sie 401-Fehler bei der Verwendung der authentifizierten API erhalten:

1. **Überprüfen Sie Ihren API-Schlüssel**: Stellen Sie sicher, dass Sie den korrekten API-Schlüssel aus Ihrem FastComments-Dashboard verwenden
2. **Überprüfen Sie die Tenant-ID**: Stellen Sie sicher, dass die Tenant-ID mit Ihrem Konto übereinstimmt
3. **API-Schlüsselformat**: Der API-Schlüssel sollte in der Configuration übergeben werden:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### SSO-Token-Probleme

Wenn SSO-Tokens nicht funktionieren:

1. **Verwenden Sie den sicheren Modus für die Produktion**: Verwenden Sie für die Produktion immer `FastCommentsSSO::new_secure()` mit Ihrem API-Schlüssel
2. **Nur serverseitig**: Generieren Sie SSO-Tokens auf Ihrem Server und geben Sie Ihren API-Schlüssel niemals gegenüber Clients preis
3. **Überprüfen Sie die Benutzerdaten**: Stellen Sie sicher, dass alle erforderlichen Felder (id, email, username) angegeben sind

### Async-Runtime-Fehler

Das SDK verwendet tokio für asynchrone Operationen. Stellen Sie sicher, dass Sie:

1. tokio zu Ihren Abhängigkeiten hinzufügen:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Die tokio-Runtime verwenden:
```rust
#[tokio::main]
async fn main() {
    // Ihr asynchroner Code hier
}
```