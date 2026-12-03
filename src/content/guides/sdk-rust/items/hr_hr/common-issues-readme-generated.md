### 401 Neovlaštene greške

Ako dobivate 401 greške prilikom korištenja autentificiranog API-ja:

1. **Provjerite svoj API ključ**: Provjerite koristite li ispravan API ključ sa svoje FastComments upravljačke ploče
2. **Provjerite ID stanara (tenant ID)**: Provjerite odgovara li tenant ID vašem računu
3. **Format API ključa**: API ključ treba biti proslijeđen u Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### Problemi sa SSO tokenima

Ako SSO tokeni ne rade:

1. **Koristite sigurni način za produkciju**: Uvijek koristite `FastCommentsSSO::new_secure()` sa svojim API ključem za produkciju
2. **Samo na poslužitelju**: Generirajte SSO tokene na svojem poslužitelju, nikada ne izlažite svoj API ključ klijentima
3. **Provjerite korisničke podatke**: Provjerite jesu li sva obavezna polja (id, email, username) isporučena

### Greške asinkronog izvršavanja

SDK koristi tokio za asinkrone operacije. Obavezno:

1. Dodajte tokio u svoje ovisnosti:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Koristite tokio runtime:
```rust
#[tokio::main]
async fn main() {
    // Vaš asinkroni kod ovdje
}
```