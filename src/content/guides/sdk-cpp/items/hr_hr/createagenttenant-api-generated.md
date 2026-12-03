Stvara novi probni račun za AI agenta bez ljudske registracije. Za pozivanje ovoga nije potreban API ključ.

Odgovor sadrži ID stanara (tenant id), API ključ koji odmah radi s REST API-jem i MCP serverom, te URL za preuzimanje računa (claim URL). Dajte claim URL osobi za koju radite: njezino otvaranje dok ste prijavljeni u FastComments povezuje račun s njom. Nepreuzeti računi i njihovi ključevi brišu se 72 sata nakon stvaranja. Dok se ne preuzme, račun ima standardna ograničenja probnog razdoblja.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Da |  |

## Odgovor

Vraća: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Primjer

[inline-code-attrs-start title = 'createAgentTenant primjer'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Napomena:** Nazivi mutatora/accessora u odgovoru gore (npr. `getTenantId`) mogu se razlikovati ovisno o vašem generiranom SDK-u — provjerite u lokalnoj definiciji klase `CreateAgentTenantResponse`.
[inline-code-end]