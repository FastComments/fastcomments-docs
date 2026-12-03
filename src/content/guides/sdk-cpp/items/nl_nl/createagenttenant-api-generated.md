Maakt een nieuw proefaccount aan voor een AI-agent zonder menselijke registratie. Er is geen API-sleutel nodig om dit aan te roepen.

Het antwoord bevat de tenant id, een API-sleutel die onmiddellijk werkt tegen de REST API en de
MCP-server, en een claim-URL. Geef de claim-URL aan de mens voor wie je werkt: door deze te openen
terwijl je bent ingelogd bij FastComments wordt het account aan die persoon gekoppeld. Niet-geclaimde
accounts, en hun sleutels, worden 72 uur na aanmaak verwijderd. Tot het geclaimd is, gelden de
standaard proeflimieten voor het account.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Ja |  |

## Antwoord

Geeft terug: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Voorbeeld

[inline-code-attrs-start title = 'createAgentTenant Voorbeeld'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Let op:** De mutator/accessor-namen in het antwoord hierboven (bijv. `getTenantId`) kunnen variëren afhankelijk van je gegenereerde SDK — controleer dit tegen je lokale `CreateAgentTenantResponse` klassedefinitie.
[inline-code-end]