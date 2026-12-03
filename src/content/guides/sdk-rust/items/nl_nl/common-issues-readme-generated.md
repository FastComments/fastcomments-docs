### 401 Unauthorized Fouten

Als je 401-fouten krijgt bij het gebruik van de geauthenticeerde API:

1. **Controleer je API-sleutel**: Zorg ervoor dat je de juiste API-sleutel gebruikt uit je FastComments-dashboard
2. **Verifieer de tenant-ID**: Zorg ervoor dat de tenant-ID overeenkomt met je account
3. **API-sleutelformaat**: De API-sleutel moet worden doorgegeven in de Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### SSO Token Problemen

Als SSO-tokens niet werken:

1. **Gebruik secure mode voor productie**: Gebruik altijd `FastCommentsSSO::new_secure()` met je API-sleutel voor productie
2. **Alleen server-side**: Genereer SSO-tokens op je server, stel je API-sleutel nooit bloot aan clients
3. **Controleer gebruikersgegevens**: Zorg ervoor dat alle verplichte velden (id, email, username) zijn opgegeven

### Async Runtime Fouten

De SDK gebruikt tokio voor async-operaties. Zorg ervoor dat je:

1. tokio toevoegt aan je dependencies:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. De tokio runtime gebruikt:
```rust
#[tokio::main]
async fn main() {
    // Je async code hier
}
```