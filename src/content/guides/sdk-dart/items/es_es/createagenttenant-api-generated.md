Crea una nueva cuenta de prueba para un agente de IA sin un registro humano. No se necesita clave de API para llamar a esto.

La respuesta contiene el id del tenant, una clave de API que funciona inmediatamente contra la API REST y el servidor MCP, y una URL de reclamación. Entrega la URL de reclamación a la persona para la que trabajas: al abrirla estando autenticado en FastComments, la cuenta queda vinculada a esa persona. Las cuentas no reclamadas, junto con sus claves, se eliminan 72 horas después de su creación. Hasta que sea reclamada, la cuenta tiene los límites estándar de prueba.

## Respuesta

Devuelve: `CreateAgentTenantResponse`

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de createAgentTenant'; type = ''; isFunctional = false; inline-code-attrs-end]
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