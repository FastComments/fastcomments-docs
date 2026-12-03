### Błędy 401 Unauthorized

Jeśli otrzymujesz błędy 401 podczas korzystania z uwierzytelnionego API:

1. **Sprawdź swój klucz API**: Upewnij się, że używasz poprawnego klucza API z panelu FastComments
2. **Zweryfikuj identyfikator tenant ID**: Upewnij się, że tenant ID zgadza się z Twoim kontem
3. **Format klucza API**: Klucz API powinien być przekazany w konfiguracji:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### Problemy z tokenami SSO

Jeśli tokeny SSO nie działają:

1. **Używaj trybu secure w produkcji**: Zawsze używaj `FastCommentsSSO::new_secure()` z kluczem API w środowisku produkcyjnym
2. **Tylko po stronie serwera**: Generuj tokeny SSO na swoim serwerze, nigdy nie ujawniaj klucza API klientom
3. **Sprawdź dane użytkownika**: Upewnij się, że wszystkie wymagane pola (id, email, username) są podane

### Błędy środowiska asynchronicznego

SDK używa tokio do operacji asynchronicznych. Upewnij się, że:

1. Dodałeś tokio do zależności:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Używasz środowiska uruchomieniowego tokio:
```rust
#[tokio::main]
async fn main() {
    // Twój kod asynchroniczny tutaj
}
```