### Errori 401 Unauthorized

Se ricevi errori 401 quando usi l'API autenticata:

1. **Controlla la tua API key**: assicurati di usare la corretta API key dalla tua dashboard FastComments
2. **Verifica il tenant ID**: assicurati che il tenant ID corrisponda al tuo account
3. **Formato della API key**: la API key deve essere passata nella Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### Problemi con i Token SSO

Se i token SSO non funzionano:

1. **Usa la secure mode in produzione**: usa sempre `FastCommentsSSO::new_secure()` con la tua API key per la produzione
2. **Solo lato server**: genera i token SSO sul tuo server, non esporre mai la tua API key ai client
3. **Controlla i dati utente**: assicurati che tutti i campi richiesti (id, email, username) siano forniti

### Errori del Runtime Async

L'SDK usa tokio per le operazioni asincrone. Assicurati di:

1. Aggiungere tokio alle tue dipendenze:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Usare il runtime tokio:
```rust
#[tokio::main]
async fn main() {
    // Il tuo codice async qui
}
```