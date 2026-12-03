Ustvari nov poskusni račun za AI agenta brez človeške prijave. Za klic tega ni potreben API ključ.

Odgovor vsebuje ID najemnika (tenant id), API ključ, ki takoj deluje proti REST API in strežniku MCP, ter URL za prevzem računa. URL za prevzem posredujte človeku, za katerega delate: njegovo odpiranje, medtem ko je prijavljen v FastComments, poveže račun z njim. Neprevzeti računi in njihovi ključi se izbrišejo 72 ur po ustvarjanju. Do prevzema ima račun standardne omejitve poskusne različice.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Da |  |

## Odgovor

Vrne: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer createAgentTenant'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Opomba:** Imena mutatorjev/akcesorjev odgovora zgoraj (npr. `getTenantId`) se lahko razlikujejo glede na vaš generirani SDK — preverite jih glede na lokalno definicijo razreda `CreateAgentTenantResponse`.
[inline-code-end]