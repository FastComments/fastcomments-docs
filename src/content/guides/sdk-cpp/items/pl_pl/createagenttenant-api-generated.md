Tworzy nowe konto próbne dla agenta AI bez rejestracji przez człowieka. Nie jest potrzebny klucz API, aby to wywołać.

Odpowiedź zawiera identyfikator tenanta, klucz API działający natychmiast z REST API i serwerem MCP oraz URL przejęcia konta (claim URL). Przekaż URL przejęcia człowiekowi, dla którego pracujesz: otwarcie go będąc zalogowanym do FastComments przypisze konto do tej osoby. Nieprzejęte konta oraz ich klucze są usuwane 72 godziny po utworzeniu. Do momentu przejęcia konto ma standardowe limity wersji próbnej.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Tak |  |

## Odpowiedź

Zwraca: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Przykład

[inline-code-attrs-start title = 'Przykład createAgentTenant'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
auto body = std::make_shared<CreateAgentTenantBody>();
body->setName(u"Acme Support Team");
body->setDomain(u"support.acme.com");
body->setEmail(u"agent@acme.com");

api->createAgentTenant(body).then([](std::shared_ptr<CreateAgentTenantResponse> result) {
    if (result->getTenantId()) {
        std::wcout << u"Tenant created: " << result->getTenantId().get() << std::endl;
    }
}).wait();
```

> **Uwaga:** Nazwy mutatorów/akcesorów odpowiedzi powyżej (np. `getTenantId`) mogą się różnić w zależności od wygenerowanego SDK — zweryfikuj je względem lokalnej definicji klasy `CreateAgentTenantResponse`.
[inline-code-end]