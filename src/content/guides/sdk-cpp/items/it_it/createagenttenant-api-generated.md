Crea un nuovo account di prova per un agente AI senza una registrazione umana. Non è necessaria alcuna API key per chiamare questo endpoint.

La risposta contiene l'id del tenant, una API key che funziona immediatamente con la REST API e il server MCP, e un URL di rivendicazione (claim). Fornisci l'URL di claim alla persona per cui stai lavorando: aprendolo mentre è connessa a FastComments, l'account viene associato a lei. Gli account non rivendicati, e le loro chiavi, vengono eliminati 72 ore dopo la creazione. Finché non viene rivendicato, l'account ha i limiti standard della prova.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Sì |  |

## Risposta

Restituisce: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di createAgentTenant'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Nota:** I nomi dei mutatori/accessor della risposta riportati sopra (es. `getTenantId`) possono variare a seconda dell'SDK generato — verifica rispetto alla definizione locale della classe `CreateAgentTenantResponse`.
[inline-code-end]