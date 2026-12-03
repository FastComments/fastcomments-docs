Stvara novi probni račun za AI agenta bez ljudske registracije. Za pozivanje ovoga nije potreban API ključ.

Odgovor sadrži ID najmoprimca (tenant id), API ključ koji odmah radi s REST API-jem i MCP poslužiteljem, te URL za preuzimanje računa. Dajte URL za preuzimanje osobi za koju radite: otvaranjem dok ste prijavljeni u FastComments račun se povezuje s njom. Nepreuzeti računi i njihovi ključevi brišu se 72 sata nakon stvaranja. Do preuzimanja račun ima standardna ograničenja probnog razdoblja.

## Odgovor

Vraća: `CreateAgentTenantResponse`

## Primjer

[inline-code-attrs-start title = 'createAgentTenant primjer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = DefaultApi();
final createAgentTenantBody = CreateAgentTenantBody(); // CreateAgentTenantBody | 

try {
    final result = api_instance.createAgentTenant(createAgentTenantBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createAgentTenant: $e\n');
}
[inline-code-end]