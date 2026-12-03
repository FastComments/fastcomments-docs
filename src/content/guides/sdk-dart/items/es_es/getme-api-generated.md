Identifica la credencial en uso: el tenant al que pertenece y, para tokens OAuth, el usuario que la autorizó.
Las integraciones la usan para probar una conexión y etiquetarla.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|--------|------|-----------|-----------|-------------|
| tenantId | string | query | Sí |  |

## Respuesta

Devuelve: `GetMeResponse`

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getMe'; type = ''; isFunctional = false; inline-code-attrs-end]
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