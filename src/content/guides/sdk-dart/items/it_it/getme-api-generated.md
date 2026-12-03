Identifica la credenziale in uso: il tenant a cui appartiene e, per i token OAuth, l'utente che l'ha autorizzata.
Le integrazioni la usano per testare una connessione ed etichettarla.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |

## Risposta

Restituisce: `GetMeResponse`

## Esempio

[inline-code-attrs-start title = 'Esempio di getMe'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 

try {
    final result = api_instance.getMe(tenantId);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getMe: $e\n');
}
[inline-code-end]