### Errores 401 Unauthorized

Si obtiene errores 401 al usar la API autenticada:

1. **Verifique su clave API**: Asegúrese de estar usando la clave API correcta de su panel de FastComments
2. **Verifique el ID del tenant**: Asegúrese de que el ID del tenant coincida con su cuenta
3. **Formato de la clave API**: La clave API debe pasarse en la Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### Problemas con tokens SSO

Si los tokens SSO no funcionan:

1. **Use el modo seguro en producción**: Use siempre `FastCommentsSSO::new_secure()` con su clave API en producción
2. **Solo en el servidor**: Genere los tokens SSO en su servidor, nunca exponga su clave API a los clientes
3. **Verifique los datos del usuario**: Asegúrese de proporcionar todos los campos obligatorios (id, email, username)

### Errores del runtime asíncrono

El SDK usa tokio para las operaciones asíncronas. Asegúrese de:

1. Añadir tokio a sus dependencias:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Usar el runtime de tokio:
```rust
#[tokio::main]
async fn main() {
    // Su código asíncrono aquí
}
```