### Napake 401 Unauthorized

Če prejemate napake 401 pri uporabi avtentificiranega API-ja:

1. **Preverite svoj API ključ**: Prepričajte se, da uporabljate pravilen API ključ iz vaše FastComments nadzorne plošče
2. **Preverite ID najemnika (tenant ID)**: Poskrbite, da se ID najemnika ujema z vašim računom
3. **Format API ključa**: API ključ je treba posredovati v Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### Težave s SSO žetoni

Če SSO žetoni ne delujejo:

1. **Uporabite varni način za produkcijo**: Za produkcijo vedno uporabite `FastCommentsSSO::new_secure()` s svojim API ključem
2. **Samo na strežniški strani**: SSO žetone ustvarjajte na svojem strežniku, API ključa nikoli ne razkrivajte odjemalcem
3. **Preverite uporabniške podatke**: Prepričajte se, da so podana vsa obvezna polja (id, email, username)

### Napake asinhronega izvajalnega okolja

SDK uporablja tokio za asinhrone operacije. Poskrbite, da:

1. Dodate tokio med svoje odvisnosti:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Uporabite tokio izvajalno okolje:
```rust
#[tokio::main]
async fn main() {
    // Vaša asinhrona koda tukaj
}
```