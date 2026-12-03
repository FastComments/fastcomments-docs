Opretter en ny prøvekonto til en AI-agent uden menneskelig tilmelding. Der kræves ingen API-nøgle for at kalde dette.

Svaret indeholder tenant-id'et, en API-nøgle, der fungerer med det samme mod REST API'en og MCP-serveren, samt en claim-URL. Giv claim-URL'en til den person, du arbejder for: når den åbnes, mens man er logget ind på FastComments, tilknyttes kontoen til denne person. Ikke-claimede konti og deres nøgler slettes 72 timer efter oprettelsen. Indtil kontoen claimes, gælder de standard begrænsninger for prøvekonti.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Ja |  |

## Svar

Returnerer: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Eksempel

[inline-code-attrs-start title = 'createAgentTenant Eksempel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Bemærk:** Mutator-/accessor-navnene i svaret ovenfor (f.eks. `getTenantId`) kan variere afhængigt af din genererede SDK — verificér venligst mod din lokale klassedefinition af `CreateAgentTenantResponse`.
[inline-code-end]