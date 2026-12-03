### Erros 401 Unauthorized

Se você está recebendo erros 401 ao usar a API autenticada:

1. **Verifique sua chave de API**: Certifique-se de estar usando a chave de API correta do seu painel FastComments
2. **Verifique o tenant ID**: Certifique-se de que o tenant ID corresponde à sua conta
3. **Formato da chave de API**: A chave de API deve ser passada na Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### Problemas com Tokens SSO

Se os tokens SSO não estão funcionando:

1. **Use o modo seguro em produção**: Sempre use `FastCommentsSSO::new_secure()` com sua chave de API em produção
2. **Apenas no servidor**: Gere tokens SSO no seu servidor, nunca exponha sua chave de API aos clientes
3. **Verifique os dados do usuário**: Certifique-se de que todos os campos obrigatórios (id, email, username) foram fornecidos

### Erros de Runtime Assíncrono

O SDK usa tokio para operações assíncronas. Certifique-se de:

1. Adicionar tokio às suas dependências:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. Usar o runtime tokio:
```rust
#[tokio::main]
async fn main() {
    // Seu código assíncrono aqui
}
```