### 401 Neautorizovane greške

Ako dobijate 401 greške kada koristite autentifikovani API:

1. **Proverite svoj API ključ**: Uverite se da koristite ispravan API ključ sa svog FastComments dashboard-a
2. **Proverite tenant ID**: Uverite se da se tenant ID poklapa sa vašim nalogom
3. **Format API ključa**: API ključ treba proslediti kroz Configuration:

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

1. **Koristite secure mode za produkciju**: Uvek koristite `FastCommentsSSO::new_secure()` sa svojim API ključem za produkciju
2. **Samo na serverskoj strani**: Generišite SSO tokene na svom serveru, nikada ne izlažite API ključ klijentima
3. **Proverite korisničke podatke**: Uverite se da su sva obavezna polja (id, email, username) prosleđena

### Greške async runtime-a

SDK koristi tokio za async operacije. Obavezno:

1. Dodajte tokio u svoje zavisnosti:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Koristite tokio runtime:
```rust
#[tokio::main]
async fn main() {
    // Vaš async kod ovde
}
```