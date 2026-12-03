### 401 Uautoriserede fejl

Hvis du får 401-fejl, når du bruger den autentificerede API:

1. **Tjek din API-nøgle**: Sørg for, at du bruger den korrekte API-nøgle fra dit FastComments-dashboard
2. **Verificér tenant-ID'et**: Sørg for, at tenant-ID'et matcher din konto
3. **API-nøgleformat**: API-nøglen skal sendes i Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### SSO-token-problemer

Hvis SSO-tokens ikke fungerer:

1. **Brug secure mode til produktion**: Brug altid `FastCommentsSSO::new_secure()` med din API-nøgle til produktion
2. **Kun på serversiden**: Generér SSO-tokens på din server, og udsend aldrig din API-nøgle til klienter
3. **Tjek brugerdata**: Sørg for, at alle påkrævede felter (id, email, username) er angivet

### Async runtime-fejl

SDK'et bruger tokio til asynkrone operationer. Sørg for at:

1. Tilføje tokio til dine afhængigheder:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Bruge tokio-runtimen:
```rust
#[tokio::main]
async fn main() {
    // Din asynkrone kode her
}
```