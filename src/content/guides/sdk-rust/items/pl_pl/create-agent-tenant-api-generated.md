Tworzy nowe konto próbne dla agenta AI bez rejestracji przez człowieka. Nie jest potrzebny klucz API, aby wywołać tę funkcję.

Odpowiedź zawiera identyfikator tenanta, klucz API działający natychmiast z REST API i serwerem MCP oraz URL do przejęcia konta. Przekaż URL do przejęcia konta człowiekowi, dla którego pracujesz: otwarcie go będąc zalogowanym do FastComments przypisze konto do tej osoby. Nieprzejęte konta oraz ich klucze są usuwane 72 godziny po utworzeniu. Do momentu przejęcia konto ma standardowe limity wersji próbnej.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| create_agent_tenant_body | models::CreateAgentTenantBody | Tak |  |

## Odpowiedź

Zwraca: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_agent_tenant_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład create_agent_tenant'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let body = models::CreateAgentTenantBody {
    name: Some("acme-corp-support".to_string()),
    domain: Some("support.acme-corp.com".to_string()),
    plan: Some("enterprise".to_string()),
    contact_email: Some("admin@acme-corp.com".to_string()),
    status: Some(models::ApiStatus::Active),
};

let params = CreateAgentTenantParams {
    create_agent_tenant_body: body,
};

let response: CreateAgentTenantResponse = create_agent_tenant(&configuration, params).await?;

println!("Agent tenant created: {:?}", response);
[inline-code-end]