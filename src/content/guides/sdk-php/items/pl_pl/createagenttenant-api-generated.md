Tworzy nowe konto próbne dla agenta AI bez rejestracji przez człowieka. Do wywołania tego endpointu nie jest potrzebny klucz API.

Odpowiedź zawiera identyfikator tenanta, klucz API działający natychmiast z REST API i serwerem MCP oraz URL do przejęcia konta (claim URL). Przekaż claim URL człowiekowi, dla którego pracujesz: otwarcie go będąc zalogowanym do FastComments przypisze konto do tej osoby. Nieprzejęte konta oraz ich klucze są usuwane 72 godziny po utworzeniu. Do momentu przejęcia konto ma standardowe limity wersji próbnej.

## Odpowiedź

Zwraca: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Przykład

[inline-code-attrs-start title = 'Przykład createAgentTenant'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Jeśli chcesz użyć niestandardowego klienta http, przekaż swój klient implementujący `GuzzleHttp\ClientInterface`.
    // To opcjonalne, domyślnie zostanie użyty `GuzzleHttp\Client`.
    new GuzzleHttp\Client()
);

$create_agent_tenant_body = new \FastComments\Client\Model\CreateAgentTenantBody(); // \FastComments\Client\Model\CreateAgentTenantBody


try {
    $result = $apiInstance->createAgentTenant($create_agent_tenant_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createAgentTenant: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]