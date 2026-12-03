Създава нов пробен акаунт за AI агент без човешка регистрация. Не е необходим API ключ за извикването.

Отговорът съдържа tenant id, API ключ, който работи веднага срещу REST API и MCP сървъра, и claim URL. Предайте claim URL на човека, за когото работите: отварянето му, докато сте влезли във FastComments, свързва акаунта с него. Непотърсените акаунти и техните ключове се изтриват 72 часа след създаването. До потърсване акаунтът има стандартните пробни ограничения.

## Отговор

Връща: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример за createAgentTenant'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Ако искате да използвате персонализиран http клиент, подайте свой клиент, който имплементира `GuzzleHttp\ClientInterface`.
    // Това е по избор, `GuzzleHttp\Client` ще се използва по подразбиране.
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