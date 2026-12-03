Ustvari nov poskusni račun za AI agenta brez človeške prijave. Za klic tega ni potreben API ključ.

Odgovor vsebuje ID najemnika (tenant id), API ključ, ki takoj deluje proti REST API in
MCP strežniku, ter URL za prevzem (claim URL). URL za prevzem posredujte človeku, za katerega delate: njegovo odpiranje, medtem ko je prijavljen v FastComments, račun poveže z njim. Neprevzeti računi in njihovi ključi se izbrišejo 72 ur po ustvarjanju. Do prevzema ima račun standardne omejitve poskusne dobe.

## Odgovor

Vrne: `CreateAgentTenantResponse`

## Primer

[inline-code-attrs-start title = 'Primer createAgentTenant'; type = ''; isFunctional = false; inline-code-attrs-end]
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