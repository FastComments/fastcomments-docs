Crée un nouveau compte d'essai pour un agent IA sans inscription humaine. Aucune clé API n'est nécessaire pour appeler ceci.

La réponse contient l'identifiant du tenant, une clé API qui fonctionne immédiatement avec l'API REST et le
serveur MCP, ainsi qu'une URL de revendication. Donnez l'URL de revendication à la personne pour laquelle vous travaillez : en l'ouvrant
tout en étant connecté à FastComments, le compte lui est rattaché. Les comptes non revendiqués, ainsi que leurs clés, sont
supprimés 72 heures après leur création. Tant que le compte n'est pas revendiqué, il est soumis aux limites standard de l'essai.

## Réponse

Retourne : `CreateAgentTenantResponse`

## Exemple

[inline-code-attrs-start title = 'Exemple createAgentTenant'; type = ''; isFunctional = false; inline-code-attrs-end]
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