Kreira novi probni nalog za AI agenta bez ljudske registracije. Za pozivanje ovoga nije potreban API ključ.

Odgovor sadrži ID tenanta, API ključ koji odmah funkcioniše sa REST API-jem i MCP serverom, kao i URL za preuzimanje naloga. Dajte URL za preuzimanje osobi za koju radite: otvaranje tog URL-a dok je prijavljen na FastComments povezuje nalog sa njim. Nepreuzeti nalozi, zajedno sa svojim ključevima, brišu se 72 sata nakon kreiranja. Dok se ne preuzme, nalog ima standardna ograničenja probnog perioda.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Da |  |

## Odgovor

Vraća: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Primer

[inline-code-attrs-start title = 'createAgentTenant Primer'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Napomena:** Nazivi mutatora/akcesora u odgovoru iznad (npr. `getTenantId`) mogu se razlikovati u zavisnosti od vašeg generisanog SDK-a — proverite ih u lokalnoj definiciji klase `CreateAgentTenantResponse`.
[inline-code-end]