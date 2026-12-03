Erstellt ein neues Testkonto für einen AI-Agenten ohne menschliche Registrierung. Es wird kein API-Schlüssel benötigt, um dies aufzurufen.

Die Antwort enthält die Tenant-ID, einen API-Schlüssel, der sofort gegen die REST-API und den
MCP-Server funktioniert, sowie eine Claim-URL. Geben Sie die Claim-URL der Person, für die Sie arbeiten: Wenn Sie sie öffnen, während
Sie bei FastComments angemeldet sind, wird das Konto dieser Person zugeordnet. Nicht beanspruchte Konten und ihre Schlüssel werden
72 Stunden nach der Erstellung gelöscht. Bis zur Beanspruchung gelten die standardmäßigen Testlimits.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Ja |  |

## Antwort

Rückgabe: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Beispiel

[inline-code-attrs-start title = 'createAgentTenant Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Hinweis:** Die oben genannten Namen der Antwort-Mutatoren/Accessoren (z. B. `getTenantId`) können je nach Ihrem generierten SDK variieren — bitte überprüfen Sie diese anhand Ihrer lokalen Klassendefinition `CreateAgentTenantResponse`.
[inline-code-end]